# Advanced Prompt Optimization on Bedrock

November 30, 2026

<audio controls src="Advanced Prompt Optimization on Bedrock.mp3"></audio>

## Summary

Amazon Bedrock team members Josh Bush Safari and a senior solutions architect gave a chalk talk on Advanced Prompt Optimization (APO): how to move to a newer model, or improve the prompt on the current one, without guessing from public benchmarks.

APO is an asynchronous agentic job. You provide prompt templates, your own sample set, a scoring method, and up to five models (the current model plus four candidates). It runs each model through the same loop — render, infer, score, analyze, rewrite — and returns an optimized prompt per model with before-and-after scores. There is no extra APO charge beyond the inference used to run the job. Jobs are available in the console or API in 14 regions, and a small job is about 15 minutes.

The loop is scored in one of three ways:

- **Steering criteria.** Up to five plain-language rules, such as conciseness or professionalism. Easy to overfit if the rule is too narrow.
- **LLM as a judge.** A rubric scored by a judge model. A blank method falls back to a default balanced judge. One judge per job; a jury means separate jobs.
- **Custom Lambda.** Your code scores the model response against ground truth. The Lambda sees the response, not the input prompt. This is the path for statistical checks or a third-party API.

A job takes one input file with up to 10 prompt templates. About 20 to 50 samples per template is the recommended range (up to about 100). Samples can include images and PDFs. Each template carries its own evaluation method and an optional optimization config. Prompt shortening only accepts a rewrite when the score holds and the prompt gets shorter. `exclude` and `optimize` tags keep legal or compliance text fixed while the rest of the prompt is rewritten.

The console shows before-and-after scores, input and output token lengths, latency, time to first token, prompt length, an estimated cost per request, a compression ratio, and the raw per-sample scores. Optimized prompts often score higher, especially on smaller models, but they can also get longer unless shortening is on.

APO today optimizes a single prompt call. Persistent prompts and tools were described as launching the following week. It does not configure reasoning level yet, and it is a different feature from intelligent routing. Non-Bedrock models were deferred to a workaround slide. The optimizer behind it is Promptimus, which the speakers said beat the other top prompt optimizers on 16 of 20 evals.

Still open at the end of the room: a Terraform provider for running APO inside a model-switch pipeline, and MCP tooling to start a job from Claude.

## Transcript

**Speaker 1** (00:00)

All right, let's get started. Okay, welcome everyone. Thank you all for joining here, joining us here bright and early. My name is Josh Bush Safari. I'm a product manager in the Amazon Bedrock team. My colleague,

**Speaker 2** (00:12)

I'm a senior solutions architect, part of the Bedrock team. Nice to meet you all.

**Speaker 1** (00:16)

And welcome to our chalk talk. We're here today to talk about advanced prompt optimization and how you can use it to actually switch models in production without disrupting customers. Now, before we get started, I want to get a quick show of hands. How many of you are still using an older model?

**Speaker 2** (00:33)

Let's go. One,

**Speaker 1** (00:37)

two. All

**Speaker 2** (00:41)

right, one maybe, yeah, 50% of the room.

**Speaker 1** (00:44)

Yeah. And then, who here has actually moved to a newer model in the last eight to 12 months? Who's been okay? That's like the whole room. Yeah. Now, out of those that have switched, right? How many of you actually measured that switch versus you know using an evaluation set versus just simply spot checking outputs. Okay, but significantly fewer people. So that gap is really what we're here to talk about, right? We know we all want to move to the latest models, but measuring that switch is hard. So you know what do you do?

![A better model just launched. Now what?](screenshots/IMG_5697.jpg)

We've seen this many times the new model just launches, and so now you have a decision to make. Now, when you try and make that switch, a couple of things happen. Well, first thing is that model output strips, so the tone, the length, the format of these newer models may be different from the model you use. And so, if your downstream application is expecting certain length of response, the newer Cost and latency is another thing, right? So just because these newer models may have a cheaper cost per token, that doesn't necessarily mean that there is a cheaper cost per request. That's because models count token differences. So a piece of text that maybe say 450 input tokens on one model means

**Speaker 3** (02:22)

450 tokens.

**Speaker 1** (02:23)

that means is that the overall cost per request might actually go up, and then that's how, not to mention even the latency times first token, etc. So this whole process takes a lot of time. So you must be asking, yeah, but like public benchmarks, they're saying that you know these new models are better. Yes, but they're better based on their data. What you need to be thinking about is, are these models better for my data based on my cost, my budget, my latency, and will they break anything in my workloads today?

![The five pillars of a safe switch](screenshots/IMG_5699.jpg)

**Speaker 2** (03:10)

So we all hear about the trust me, bro benchmarks, right? And this is what we're trying to solve for here. What are the pillars for switching safely and effectively from model to model. Well, the first two things, like this, is like one to five, but actually I like to group them a little bit. So one and two. One is like what is my failure mechanisms? What are my anti-patterns? Number two is actually what's my baseline? What is my valuation? What is good? How do I define it? Three is the most fundamental, which is the scoring mechanisms. How am I evaluating, based on my data, the outputs of the LLMs? Especially when you're evaluating not just one model or one model family, this becomes very complex really quickly. Imagine you have three model families, four different models, different tiers. For example, now the models are coming with different tiers. The prompts. That's another aspect. When you move from prompt to prompt, so you're evaluating these models across model families, model tiers. But if you don't modify the prompts, you change the prompts. You actually are not doing a fair evaluation because these models are trained differently by design. They have different weights. They have different biases. Anthropic has their own policies. They have their own philosophies, and they train these models accordingly. So just using a blank prompt is like asking a genie to drop you a house on the sky instead of just falling off your head. Finally, once you do the evaluation and the prompt optimization a couple times, then you can ship finally to production. Now, out of all these five, which ones are the most difficult? You think, in your opinion? Anyone? Scoring. Scoring. Scoring. Exactly. Scoring is the most difficult part of evaluating a model. Yes. only if you really know your baseline and scoring is custom to you, right? What you might care about during scoring is not what someone else might care about. So it's very dependent on the work.

![Advanced Prompt Optimization](screenshots/IMG_5700.jpg)

**Speaker 1** (05:32)

Exactly. So really, what we built here, going back a second, is it's a tool that basically does tools for you, right? So this is. called advanced prompt optimization on Bedrock. Quick show of hands, how many of you actually heard of APO or actually used it on Bedrock yet? Okay, small,

**Speaker 3** (05:52)

cool.

**Speaker 1** (05:54)

So yeah, that's what we're that's what we're here to talk about today, right? So what is APO? It's essentially a tool that has two main use cases. Use case number one is helping you helping you migrate to newer models, and use case number two is actually improving performance of your prompts on the existing ones. And so the way it does that is that you essentially provide prompt templates, and then you provide your evaluation or sample set, and then you select your scoring or evaluation method. We're going to cover the evaluation method in the next slide, and then you can select up to five models. So your current model, which is your baseline model, plus up to four additional models, and APO supports all the models. And then what it does is it goes in a loop and it optimizes and creates an optimized prompt for each of the five models, and then what you get back is the four and after score and an optimized prompt for each model. So essentially, what you're doing with APO is you're taking every model, the five models that you pick, and you're getting the optimized prompt there. So now you're able to compare apples to apples. If you just take the optimized prompt of your current model and try and feed that to another model, say your main synoptic model, you might think you're getting an apples-to-apples comparison, but you're actually not because that model could actually be even better with its own optimized prompt. So that's what APO helps you to do. Oh, a couple more things. So in terms of APO itself, so it's an asynchronous process, right? So the job can run for small jobs. It takes about 15 minutes. If you have a large sample set, it might take an hour or more to run. Key thing I want to point out is that in terms of pricing, we do not charge extra for using APO. The only thing you're paying for is the underlying cost of the models and running the inference for the testing.

**Speaker 2** (07:43)

Let me let me just add to this. Think about it from one second. Oh, question from the from

**Speaker 4** (07:48)

yeah.

**Speaker 1** (07:52)

We need to check. Otherwise, if you meet meet us outside, meet us outside, and if you have any questions, we'll give you our emails. If

**Speaker 2** (08:00)

you if you have a particular slide that you want us to scroll over, we can measure through that data as well. Yeah, and then we've got a resources slide at the end, so take a picture of that. Yeah, question. Yep. So, if I understand correctly, your question is: What this is doing is that this is helping you select different models outside of Claude. Is that the question? Not necessarily. We're going to get back to the valuation side in in one bit. But good questions. Evaluation mechanisms are going to come up just on the next slide. Actually, any other questions before we move on?

**Speaker 5** (08:55)

Sir.

**Speaker 1** (08:58)

Compare. Yes, you get a before and after score, and you can essentially do that comparison again. And we have a little video demo where you will see what it actually gives you. You'll have a

**Speaker 2** (09:07)

you have a sense of the output as

**Speaker 3** (09:08)

well.

**Speaker 1** (09:09)

So it's available in the console or an API, 14 regions, and as you know, we continue to expand the regions available over time. So now, next, we're going to actually go into that optimization loop of the API. Just talk about how it works.

![The optimization loop](screenshots/IMG_5701.jpg)

**Speaker 2** (09:24)

So, as you can see, this is almost like an integrated loop, but it's agentic in nature, right? What do I mean by this? You start with the render system prompts, sorry, not system prompts, the prompts and the context, and you start running inferences. Those are inferences with your prompt against the target models. Those target models are going to get us outputs are going to get a score, and that score is going to be used to analyze the prompt. Where is my output for that model? My answer now is kind of shortcoming. It's not good. Maybe it needs something. Let's rewrite it. And the rewrite mechanism, the agentic loop will start writing what it needs. Maybe it needs more context on the prompt to be able to come up with the right answer. Maybe it just needs less noise. And then recursively, you'll do a loop again, and it'll retry again with that rewrite. Run the inferences again, score it again, analyze it, and rewrite it. You'll do it several times until it gets to an optimized prompt for that target model, and the scoring mechanism, so going back to the question, can come in three different flavors.

![Three evaluation methods that define good](screenshots/IMG_5702.jpg)

**Speaker 1** (10:46)

So APO supports three different flavors. Let me talk to the exactly the easiest one. The steering criteria is just simple language, natural language. You can have up to five, so you can say things like, "I want to evaluate based on conciseness or professionalism," or I just want to care about the format and return down the table. Then, in the middle, you can use an LLM as a judge. So obviously, this can be a little bit subjective, and it's only as good as the rubric that you create. But ultimately, you can select several judge models and use them and create a rubric to actually score the model response and try and get it as objective as possible. And if you really want to determine if your result, you can use AWS Lambda, right? So here you're just literally writing code function that is being scored against your output, the model output response, and it's being measured against the ground truth that you provide to actually give you a score that then feeds into that mechanism. And I want to mention that for lambda function, it's important to give a ground truth. For the others, it's kind of optional, but the lambda function doesn't actually see the input prompt. It sees the model response, and then it's able to only compare whether that response is good or not by comparing it to a ground truth. And the other two evaluation methods, they actually see the input prompt as well. So now that we know what the three evaluation methods are, let's talk about what to use which.

![Comparing the three evaluation methods](screenshots/IMG_5703.jpg)

**Speaker 2** (12:14)

So let's talk about the evaluation mechanisms. Only one, a couple hands were raised when we talked about who had an evaluation framework for the for the LLMs. A gentleman, a friend from down under itself, and some folks from on the back as well. But let's start with simplicity to complexity. The top is three criteria. When you already know what good is, you know a gentleman here actually raised a really good point. You need to understand what the business is. If you already know what you're trying to target, if you already your output is very predictable, it's very simple for you for your business. If you can define it correctly, it's a steering criteria. If you need to have it use certain tone that is maybe friendly, or you need a particular way of saying things that maybe sound like Shakespeare, or it has to sound like like for medical purposes. If it's something very high level, use a steering criteria. The evaluation framework it's simple, but we'll get the results that you want in terms of optimizing the prompt for that particular requirement. LLM as a judge is where we start building rubrics. Here is where we start building how you define accuracy, right? Raise your hands here. Who's used the LLM as a judge before? Okay, about 50% of the room. What did you experience with it? Anyone wants to share? So the so the gentleman here said you have to be very specific when you're building your rubric. You need to understand your business. Correct me if I'm wrong, sir. You need to understand your business. You need to define it correctly, because at the end of the day, we're going to make sure that the judge itself, the biases that it might have, are overridden. Sir, is that what what you said? That's paraphrasing a little bit, but I just wanted to make sure I got the spirit of it. Finally, the custom lambda. Custom lambda is your managed. If you already have an evaluation framework, if you're using statistical analysis with LLM as a judge, and even some natural language processing, or even like a third-party model to evaluate, you can just plug it into a lambda, call those APIs, get that data, analyze it, and get back the score that advanced APO is going to use to define what is good for that model prompt combination. And if you're really not sure,

**Speaker 1** (15:00)

you can actually just leave it blank your first time round, right? If you leave it blank, we'll actually choose a default LLM as a judge for you, and we've got a pre-created rubric that's just basically a balanced one. We've got the full rubric available in our user guide, and that'll just kind of do a quick baseline for you of what that is, and then you can tweak that in subsequent iterations. But the main thing we want to stress here is that your scoring and the rubric that you create is super important because if you create the wrong one, you're basically maximizing or optimizing for the wrong thing. So think of it as like garbage in, garbage out, essentially.

**Speaker 2** (15:31)

Yeah.

**Speaker 1** (15:34)

Any questions on the slide?

**Speaker 2** (15:36)

Any questions on evaluations? Yeah. You know, feel free to. These are chalk talks, guys. Anytime.

**Speaker 1** (15:40)

So we're here for you guys.

**Speaker 2** (15:54)

So that'll be in the valuation framework, right? So, for example, let's just say that if you are talking about the steering, let's just say. Actually, I'm going to ask you a question. For overfitting purposes, if you're thinking about steering criteria, I'm going to give you overfitting for each one of these evaluation frameworks, right? If you wanted to say only one, like if you're really strict on your steering criteria, the model will reward only that. So even if it's not accurate, for example, let's say you pass information that is expecting something. Let's just say that you want the model to just say yes,

**Speaker 1** (16:29)

even when it should say no. When you start using the string criteria and you're very strict in this, like very biased like criteria, you can have a situation where it's going to overfit into that. It's gonna look into rewarding the times the model said yes when it should have said no. So you gotta be careful here. But I would say it's like diversify your sample size because if you have too many samples that are similar or together, that's another one. So if you have some hard samples and very varied ones, then you're less likely to have that, and then always keep some sample evals aside. So once it actually generates your optimized prompt, then you run it again on those new unseen samples and make sure that it's still giving you that response. Does this process

**Speaker 6** (17:13)

do that validation set as well, or do you do that? You'd

**Speaker 1** (17:17)

have to manage that step. So

**Speaker 2** (17:18)

you always have to bring your own data, by the way, so the especially like your prompts and your context comes from you. At the end of the day, these value propositions come from your data. LLMs are widespread. It's your data which brings it value. Were you guardrails? Yes. So, if I understand your question, is can I instead of using like these frameworks, I can just have guardrails to steer the model? Oh, your current guardrails. And how would you? Let me ask you. I'm assuming you already are doing some of this. How are you? How are you doing with your guardrails? Are you like? Is that part of the prompt itself, or is that a other post step? You could do that, yeah. So if you already have like the guardrail like ID, you can just pass that through, yeah.

**Speaker 1** (18:36)

Then the guardrail would apply anyway, right? I

**Speaker 2** (18:37)

mean, if it fails, it'll give you a zero score, right? If the guardrail blocks that output, you get a zero score. That's how you use it in that in that matter. Does that make sense?

**Speaker 1** (18:46)

So depending on how like your guardrails are implemented, they may just be applying on all of your model calls in Bedrock anyway. So in that case, if you're running an ACO job, your guardrails are going to apply to those jobs, those optimization jobs, and so if the guardrail triggers, you're not going to get a back score. So it's going to. But in the lambda, what the gentleman is asking is, if you put that on the lambda, technically the lambda can just say it triggered the guardrail. Yeah. Give it a zero score or a positive score, depending on what the reward system

**Speaker 7** (19:15)

is.

**Speaker 2** (19:23)

Right. So the gentleman here is a very good point. Depending on the model, you might have first of all the model has your own guardrails, and then on top of that, if you have your own custom guardrails, you might get different performances because sometimes the models will pass through the answer, sometimes they'll block it. Is that correct?

**Speaker 1** (19:40)

Question in the back. So this MPO tool does not support multi-agent evaluation yet, right? It's really optimizing prompt for a single single call right now. So we're working towards that.

**Speaker 2** (19:54)

But I want to add one caveat to this: is that the prompt, the original prompt for the agent, is fundamental, and if you have multi-agent workloads, you can just take those prompts, and if you already know what the outputs are going to be and it's going to be passed to that agent, these are just traces. If you think about it, if you already have something on production, you can just take the sub-agent, what the context is, is going to be what is being fed by the other model, and try to see if optimizing the prompt gets maybe the model to give you better better accuracy.

**Speaker 6** (20:28)

Another question. It's a fully

**Speaker 2** (20:37)

managed it's a fully managed solution on on AWS. So if it sits on your account, you have only you can see the like you can see it, like your data stays within your system.

**Speaker 6** (20:47)

Right, but is there a Terraform provider for it so that when we switch models in Medrock through Terraform or something, we can test the new model as part of that pipeline?

**Speaker 1** (20:59)

Okay,

**Speaker 2** (21:00)

let's get follow up. Take a meet us outside. Yeah. Good question. Question.

**Speaker 7** (21:04)

So, how does this model fit intelligent from talking now?

**Speaker 2** (21:21)

Well, I think it's a two

**Speaker 1** (21:22)

different service. Yeah, they're two different things, right? In one case, you're trying to figure out which model should I route to. Here, what we're saying is, if you know what if your model is working in production, you want to switch to a newer model, but you can't just take the prompts and move them as is. You need to actually optimize the prompts on those newer models to get a good comparison of them before you can switch. So this is about that prompt optimization process.

**Speaker 2** (21:48)

Right. In some workloads, the the routing works, but you know, depending on the task itself, that the routing can be a little you know a little challenging. It was a question in front. Question

**Speaker 3** (21:59)

in front.

**Speaker 8** (22:00)

For the LM as a judge, are you able to get like multiple judges to score a particular like jury system? Yeah, basically your paper. Okay,

**Speaker 1** (22:09)

right now you can select one judge. Then there's nothing stopping you from running multiple jobs with multiple judges. I

**Speaker 8** (22:15)

see.

**Speaker 1** (22:15)

And then yeah, and then just comparing those results.

**Speaker 2** (22:18)

Right. Because that way you can you can see that if you see like the judges have different scores, you can just aggregate those scores. But then,

**Speaker 8** (22:25)

wouldn't that mean that like because you're running individual runs, if you can have deterministic output for each of these runs, it wouldn't be?

**Speaker 2** (22:33)

Well, technically, with the jury system, what the gentleman here is mentioning is that LLM as a judge has a custom. It's called LLM as a jury, where you have a swarm of agents, and they score independently. And then you get, depending on the model provider, you might even get like a aggregated of the scores, and you average it out, or you can get the mean. You can start doing statistical analysis on those scores. The answer is that you can. You can just run five jobs, for example, and then reduce the judges, and then just average those scores out, and that will get you the same consensus, because at the end of the day, you want to make sure that those those judges are independent, right? You're not going to say judge A, this is the score from judge B, because if you do that, you're just introducing more noise to the evaluation framework, right? It's a it's a great question. Actually, I did write a paper on this as well. So yeah, but

**Speaker 1** (23:24)

yeah, but basically, like the legal design, you to figure out how you want to weight the responses of the different judges. Maybe you trust one judge more than the other, depending on how you're not necessarily part of the map. Right.

**Speaker 2** (23:34)

Questions.

**Speaker 9** (23:37)

If I would like to evaluate my agent who actually takes agent actions. Like like like

**Speaker 2** (23:44)

what kind of actions like tool calling, tool

**Speaker 9** (23:47)

calling, MCT calling, writing, changing configuration. Would I use the same evaluation framework or it's a bit meet us

**Speaker 1** (23:59)

meet us outside? Yeah, me that's outside. So right now, as of today, right now it supports the main prompt. But next week we're also launching four persistent prompts and tools. So you'll see that kind of go out there as well. I don't want

**Speaker 3** (24:14)

to say

**Speaker 2** (24:14)

it out loud. Actually, there was one question here in the front, and then we come.

**Speaker 4** (24:23)

I have two questions. One is this available in GovCloud?

**Speaker 1** (24:26)

Sorry,

**Speaker 4** (24:27)

Dow Cloud.

**Speaker 2** (24:27)

It's available in GovCloud. It is not available

**Speaker 4** (24:30)

in GovCloud. Okay. Second one: I have assumed that I have a system running already in production three, four months, and I have traces. Okay, I have the prompts, and then I have what's the output of the model, and I use a certain model. I take a sample of those traces. Can I feed it into the newer model to get that scoring mechanisms?

**Speaker 2** (24:50)

Yes, that is literally the best. The best. Okay. And if you, I do want to talk to you about like your like the meetup. Like I want to hear more about like you know your use cases. Yeah. The last question in the back, and then please. It's a. It's a. It's based on in a research paper in our architecture design that we're going to talk about in coming on the later slides. Yeah, yeah, yeah. Read the research paper as well. Yeah, there's a QR code. You know, another question, right? You got a few more questions.

**Speaker 1** (25:36)

Okay, perfect. Yeah,

**Speaker 2** (25:37)

awesome. All right,

**Speaker 1** (25:38)

cool. So we talked about the pre-evaluation methods. Now let's just look quickly at what the input file of APO looks like. So every job gets one input file, and you can have 10 prompt templates per file. Now, in terms of the actual things that you put inside the file, it's very simple. So you've got a template ID, which is the name, and then you've got your prompt template. So this is the actual prompt that you're providing. You can see that I've got variables kind of referring these double curly brackets. Below that, I actually have an evaluation method. Here for this one, I've selected steering criteria with those two natural language things that I that I mentioned. But again, this is optional. If you leave this out, you'll just use the default LLM as a judge. And then underneath that, you've got an optional parameter called optimization config. So we talk about this in the later slides. Essentially, you can enable prompt shortening. So by default, the optimizer doesn't care about prompt length, but if you switch on prompt shortening, it will care about. And right below that, you can add in your evaluation samples. So here you have the values that you give the variables here, and APO also supports multimodal, so images and PDFs that you can provide, and then you can provide your optional browser as well. On the right-hand side, we have some limits, but essentially there's 10 prompt templates per job, and you can have about 100 samples per templates, and each sample can then have 100 supporting multi files. So there's a lot that you can do, but again, this is meant to be like a tuning tool, not necessarily a regression suite. So just bear that in bear that in mind. In terms of how many samples we recommend, typically 20 to 50 samples per prompt template seems to be the sweet spot.

**Speaker 2** (27:31)

And going back to the overfitting, like if you can diversify some of these, that's a way for you to like make sure that if you're getting as many potential outcomes possible that you already know based on this. Like if you already have traces, you just take like the one the most variant of the answers that are still considered correct, and you pass those.

**Speaker 1** (27:51)

And then because in each file you can have 10 different prompts that you're optimizing for, right? The evaluation method for each prompt template actually lives in that file and not in the API request. So what that means is the API request only really you specify the name of the name of the job, the models, and then where the input file is located and where you want the output stored. So you can have different evaluation criteria per prompt, right? So as I mentioned, you can have 10 prompt templates per day. So with that, let's just go through quickly what this looks like in Console. So what we did here is we just created a we created an input file similar to the one that you saw before, and we used a Lambda function for the Syrian criteria, and we used essentially a support strategy, but really, what I want to focus on in this video is what the creation process looks like and what the outputs look like, so you can see them for yourselves. So here, what I'm going to do is I'm just going to put in my name for the for the APO job. I have my legacy or my current model, which is Claude 4.5, and I'm going to test Sonnet 5.5, Haiku 5.5, an Amazon Nova model, and then GPT 6 as well. So it doesn't necessarily need to be modeled in the same provider. Then here I'm going to basically press in my input file, and then where I want my results to be output. Then I hit create optimization job, and then a couple minutes later, in this case, it took about 14 minutes because it was fairly simple job with 30 samples. I get my results. All right. So what you'll see now, once it scrolls down, is that you got the before and after scores for each model. So this the optimized prompt and the the original prompt for each model, and so you're able to compare that. You're also able to get the input and output token lengths, the latencies, the time to first token, and then the actual input prompt template length. Now, if you actually know the cost of your models as well, what this will calculate for you is the cost per request once you once you enter in those detailed metrics, and then on the next screen, what you'll see is a little bit more detailed metrics. So you will be able to get the original prompt and the optimized prompt on a per model level.

**Speaker 2** (30:15)

Somebody was asking this before, yeah?

**Speaker 1** (30:16)

Yeah. And then right at the very end, you will see the compression ratio. In this case, we turn short and long, and so this is the optimized prompt.

**Speaker 2** (30:25)

This is the

**Speaker 1** (30:28)

optimized prompt, and then you can actually look at the the raw results as well. You can see what happened, how each sample scored against that hearing criteria, and all that good stuff.

**Speaker 2** (30:43)

So, the good of this tool is that it allows you to start not only seeing how the model that you have available to you can fare against your task, but also what is that going to cost you. You might want to run APO with a model tier that is less on cost for your task, and see how that accuracy meets what you already have on production. So you might be able to save money. Right now, everybody's trying to save on cost. These model providers are great, and we have some cash, and we have mechanisms that to save money. But at the end of the day, everything is running still on tokens based on your task, and this is what IPO does. And you can run these estimates, and then you can bring the you can bring the case. Hey, look, this model tier that we're not considering that is maybe lesser than what I'm currently using for my use case is just as good, if not better. Should we do a migration? And if you do a win for the business, you know the business is going to love us. You know we're all tech people. Tech people loves you know that we we we get pats in the back when we save the company's money, or we make the company money. So keep this in mind. I know I could put the trust me, bro, benchmarks, but we have some trust me, bro benchmarks. Out of open source value like data samples across multiple tasks, we tried different methods and run them against different models, and we did an IPO to see how the model, like the system, improved the prompt scoring for those tasks. And as you can see, the scores went up from between 20% to sometimes over 50%, especially on the lower tier models. Now, one caveat that I want to mention is: look at the look at the input tokens. What do you see there?

**Speaker 2** (32:43)

went up. It went up, right? So somebody's gonna say, "Geez, Claudia, this is great, but now it's gonna help me more. It's gonna be more expensive for me. I don't need this. This is I don't I don't want to have to spend more money. You just told me I was supposed to save money." Well, if you go to the next slide, you're going to see.

**Speaker 1** (33:03)

So we actually have two controllers, right? So the one on the right is what we'll be talking about: prompt shortcut. By default, the optimizer only cares about quality alone, and so usually, right? How do we improve quality by providing more detail, by providing more instruction, more context, and that improves that increases prompt length. So with prompt shortening, it adds a new constraint to the optimize the optimization loop. Essentially, it says that the new optimized prompt that's generated only accepted if the score for that optimized prompt is at least as high as the current score that's there, and then the length of that prompt has to be shorted, and if not, you get your original prompt back, and then it goes through another loop. So that's essentially what the prompt shortening does. We actually also give you the compression ratio. So here, if you have a compression ratio of 0.72, 0.72, that means that the overall input prompt is now 28% shorter than the original

**Speaker 2** (34:03)

for the same address,

**Speaker 1** (34:05)

for the same address. That's right. And then on the left-hand side, we actually allow you to also control which parts of the prompt you want to optimize. Right. There's many use cases, especially for example in compliance language or legal disclaimers, where legal says, "Don't touch this. Leave it exactly as is. So in that case, what you would do is you would simply take that text and you would wrap it in an exclude, or if you know you want to optimize certain parts, you wrap them in an optimized tag. And so then that the optimization is only focused on the things inside or outside those tags.

**Speaker 2** (34:40)

Any questions? Yep.

**Speaker 8** (34:43)

For the models that you run APO with, are you able to also configure like the reasoning level for each of them? No, that's coming. Okay, that is coming.

**Speaker 2** (34:57)

There's a lot of things. Question in the back.

**Speaker 1** (35:13)

So the

**Speaker 2** (35:14)

question, the gentleman is asking if they can use a fine tuned model from SageMaker for for this, well, no, not

**Speaker 1** (35:29)

necessarily. There is a workaround of how to use models that are not available on Bedrock. We actually have a slide on that. We'll come to that right at the end. Have

**Speaker 5** (35:38)

you guys built any MCP tooling so that I can initiate all this through Claude.

**Speaker 2** (35:46)

No, I think there was.

**Speaker 8** (35:48)

I

**Speaker 2** (35:50)

think there was. I think there might have been.

**Speaker 1** (35:51)

We'll follow up. Let's

**Speaker 2** (35:53)

let's let's take this off. Like, give me outside. We I know that there's a lot of MCP service being created for services. Maybe this. Yeah. Okay. Question.

**Speaker 8** (36:01)

Bit of a follow-up based on the SageMaker comments. What about like third-party inference provider like Fireworks or Base 10?

**Speaker 1** (36:09)

Exactly that. So basically, any model that's not on Red Rock, we have a slide.

**Speaker 8** (36:13)

Okay.

**Speaker 2** (36:15)

Any other questions? Yeah, gentlemen. Is

**Speaker 5** (36:18)

it a good way to before we start development here put everything on this?

**Speaker 2** (36:29)

Correct. So that's a good question. So the gentleman here is asking: Should I start using this before I go into production with a new system, or before I even start developing? The answer is that you might want to see if you already have a prompt that you created, right, based on your business needs that are like how you define them. You might want to see like if you have a target model already in mind, how much improvement you can get on that prompt, and you can build that rubric and then run it, and then if that optimizes, then you implement that new the new prompt, so yeah, absolutely, you can do the

**Speaker 1** (37:03)

very least, right? If you're happy with the new model, you might want to just try that this problem shortly, right? You might just be able to get a couple percentage points of. I

**Speaker 5** (37:10)

mean, to identify the new model which is keeping you know use cases as well, that we can is a use case that we can use.

**Speaker 2** (37:18)

Well, keep in mind that the idea here is that it's always going to improve the prompt, and the reward system is going to be driven by the improvement on that prompt. So you might get a better score across different model providers or different model families for the what there will be across different prompts, right? Like at that point, you're on your seed prompt is going to be broken down into the one or two or three different prompts or five prompts, depending on the job size, right? So just be mindful of that. It's not going to be like a naive evaluation. Like it's not going to be a way for you to like naively select. Okay, this model is going to be the best, right? Like, any other questions?

![Promptimus: the research behind the optimizer](screenshots/IMG_5704.jpg)

**Speaker 1** (38:02)

All right. So the next slide is. I think there was a question from the back about how this all works.

**Speaker 2** (38:07)

So if you want to take that, you know, your phone and take a picture with a QR code. Promptimus is the architecture design behind APO, and it actually has outperformed across different evaluation frameworks. 16 out of the 20 evaluation frameworks the other top other six evaluation mechanisms and optimization of prompts. Any other any questions on the architecture and the architecture of Prophimus and the paper? You can read it yourselves, of course. But you know, here is for you. You know, send actually a light read, not too not too heavy. Question.

**Speaker 6** (38:54)

Slightly separate question, but do you use Promptymos for your non like just for regular prompting as

**Speaker 2** (39:02)

well? What do you mean by regular prompting? Just naive creating a prompt, just asking like, well, I mean, like it's actually it's going back to the original question, right? Like, can you start like if you already have if you probably need a seed prompt, whether or not you created it by hand or you created it using LLMs. Like you can use that as a starter. You know, at the end of the day, we like humans and LLMs. We have biases. That's unfortunately what the robots are inheriting from us. They have opinions. So either you wrote it by hand or you used LLMs. You use the system. You can create it and then run the API. Right. No, I'm not

**Speaker 6** (39:41)

talking about video, but just in general, if you're starting with problems and you want

**Speaker 2** (39:47)

to just write it, just generate it. Yeah.

**Speaker 6** (39:49)

Do you write your scratch prompt and then go through prompting us to

**Speaker 2** (39:55)

optimize it? Yeah. You could technically have like a very small prompt, like as you know, you know they you have to you have to you have to tag it as a prompt, right? So, and then they'll build it from scratch. Yeah, question for you. So, if I understand your question, the question is: How do you keep this fresh with the context, the different, like especially with the genetic solutions? How do you like deal with the variate, like the variate variations of input out? Also, like empirical, what is failing on that prompt? Well, you can build that framework like based on your business need. Let's just say you have your lambda lambda evaluation framework. You can send traces back to the user to the lambda evaluator to see where is that prompt output combination failing, and that will be like the reasoning behind it. At the end of the day, you can use it. You can get that through statistical analysis, natural processing. You might want to do like you know maybe like like a vector to see how closely related maybe the if you really want to get statistically like how related the relationship between what you're expecting and what you're not expecting. If you already have like an embedding that we consider like good relationship wise, or you can just use a little learning to just embed it into the lambda evaluator, and then that feedback will be sent back to the user. You could build that as part of the lambda evaluator.
