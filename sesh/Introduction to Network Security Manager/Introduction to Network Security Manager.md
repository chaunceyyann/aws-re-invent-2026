# Introduction to Network Security Manager

December 4, 2026

<audio controls src="Introduction to Network Security Manager.mp3"></audio>

## Summary

Network Security Manager is the successor to Firewall Manager, which is in maintenance. Firewall Manager kept scope, rules, and logging in one policy, and customers ended up with thousands of them. NSM splits that into five resources: rules, templates, policies, scopes, and deployments. A policy holds the inspection and configuration rules. A scope targets accounts, organizational units, resource types, or tags, with AND, OR, and NOT. A deployment binds policies to a scope and keeps applying them as new resources show up.

Two operating models, and they can be used together. A template packages rules in a fixed order, with versions you can pin in production and roll back. Policy merge stacks a shared rule set with a local exception, and each policy in a scope needs a unique priority so the result is deterministic. The demo was WAF. The recommended order blocks the cheapest, broadest threats first: anti-DDoS, IP reputation and managed rules, then customizations and exceptions, with paid rules last. WAF labels let one application opt out of a global rule without copying the whole policy. NSM can retrofit a resource that Terraform or CloudFormation already owns, and it only writes the part it manages. Cross-region support is a stated goal for next year, not available yet. A migration tool from Firewall Manager is planned; until then the suggestion was to move policies across in draft mode rather than in one cut. New features on the downstream firewall are supposed to appear in NSM within about two weeks of launch. The room's demo was WAF. An automated internet-firewall mode, security groups, and network firewall are the types called out as coming.

## Transcript

**Speaker 1** (00:21)

Not that I could really see you anyway. There's these very bright lights in my eyes, so if you're getting frustrated because you're waving your arms around, we do prefer to wait for questions to be at the end. So with that, let's go ahead and get started. Security is if you're an old timer like myself, it's people, process, technology. How many of you have heard this phrase before? All right, some of you. Very good. Appreciate that. And this is really what we're going to be focusing on here. You're the folks that are going to have to make things happen. You have varying degrees of process that's in place. Our obligation, effectively, is to provide the technology that's going to make that possible, and we're going to talk about things in that order. So, first part, the people. That's you, folks. There's different types of groups. Of course, in product management world, we call these personas. It's just people, people with responsibilities, people who have to get things done. They have varying degrees of expertise and responsibilities. Hopefully, there's alignment between those two, and they have to make stuff work with these other people. So we've got cloud architects, security managers, network admins, app dev folks. So if you don't mind, I'd like to ask maybe a show of hands: How many of you would consider yourselves to be, say, cloud architects or people of that general group? All right, maybe got a third of you. All right, thank you very much. Anybody explicitly responsible for security? Maybe it's in your title, or yes, I'm the security person.

**Speaker 2** (02:00)

Good.

**Speaker 1** (02:01)

Fewer people. All right, that's fine. Network admins. Okay. How about app developers?

**Speaker 2** (02:11)

One. All

**Speaker 1** (02:12)

right. Two. Two. I'm sorry. All right. We might make fun of you a little bit here, so my apologies in advance. But just because you're in the minority here, and generally speaking, that's a big part of the change there. All right, so thank you for that. Yan, what do we want to know about these guys?

**Speaker 3** (02:29)

Anyone here today? We're talking about network security manager, especially for the central, the cloud architects. Is anyone using Firewall Manager today to do their responsibility? Two, three, okay, half a dozen. Yeah, I think yeah. The teams you're working on. How many people are

**Speaker 1** (02:48)

you working on together to actually do security for your at least cloud-based org? Is it one to five? How many? Just you? You alone?

**Speaker 3** (02:57)

Two? Two

**Speaker 1** (02:58)

of you. All right. How about one to five? All right, small groups, five to 20. Who has more than 20 people working on security? No, a one. All right, congratulations. Got two. You're the you're the winner there. Okay, so that's the people part. Let's talk about process. Now, we're going to ask questions again, but a warning: if you are within visual sight of your boss, you don't have to raise your hand on this question. Okay? So, three little areas here. On the far left, we've got sort of a little chaotic thing. Yes, we talk to each other; we know what's going on, but it's not necessarily fully documented. All right, you can close your eyes if you want, or not answer. But how many of you think you're maybe in a very ad hoc type of environment with regards to how you operate? All right, pretty good. Yeah, I notice the hands are much lower now. By the way, okay, the middle section here. We have a process. We document some things, but maybe over time things erode. Yes, I've got a nice requirements document, but do we really have some validation reporting on how it went through that process? How many of you think that you're in a semi-documentation process? Okay, good. And then finally, you are locked down and you are locked in. I've got the NIST framework CSF tattooed on my right arm, on the bicep, of course. How many of you are really strongly implementing that? All right, all three of you. All right, well done. Okay, again, it's the people, it's the process, and now we're going to start talking a little bit about the technology. As we mentioned, Firewall Manager is the tool that's out and available today. Its successor is Network Security Manager. That's what we're primarily going to be focusing on to explain as to how we're working. They both have some very key components. First on is my little catchphrase here. It's always on scalable security. What do we mean by that? All right. So as we mentioned, we've got the one gentleman out there who's on the app dev side. They are creating all. This is why you went to the cloud, right? So we can just scale stuff out all the time. We're going to start creating all sorts of objects out there that are doing good work for our business. Great, but they may or may not be secured as they go live. In fact, just maybe a quick question on this process: How many of you do deliver security simultaneously as new workloads or new network elements go live? Just these guys? Are you guys all at the same company? No. Okay. Good job. Well, congratulations on that. What both firewall manager and network manager do is that when we detect that there's new assets that come live, and we have an intent statement which says nothing that's a internet facing or with this particular tag should be on the network unless I've got security. That's what we do automatically. As it goes live, we detect it. We actually create a firewall. We connect it to the appropriate aggregation point, and then we apply a particular policy on it. All right. So that's the always-on scalable security story. Now, there's another point there, which is about having consistent security. And what we mean there is, as we've deployed these individual firewall types, we want to make sure that the policy we want present there matches effectively our golden image on our firewall manager or network security manager tool. So, if by chance we've deployed something and then someone goes off independently and makes that thing go away, the tool will automatically go back and say, "Nope, that thing has to be there," and we'll stand that firewall back up again. Similarly, the policy that's operating there might be denigrated a bit because, again, someone went in there to the native console or through some IAC piece and made some changes that, again, don't align with our golden image, our desired state. And for those of you who have to undergo audits, you have to prove that we know exactly what's being done on these particular control points. Again, both firewall manager and network security manager will bring that back in sync with the golden image that we have in place. All right, so that's the always on focusing on consistent security.

**Speaker 1** (07:36)

So that's what we have in common across these. We're going to talk a little bit now about what's going to be unique and specific to Network Security Manager. But to do that, we're going to go back in time. We're going to talk a little bit about Firewall Manager itself. For the few of you who've actually been using Firewall Manager, this is what drove the big changes with the Network Security Manager. The problem that we hadn't say the problem, but the way that it operated, okay, it was a problem for some folks. It was enough that we needed to change things. It was that the policy structure was a big monolithic blob. Everything, the scope environment, in other words, where am I going to apply these policies? Which particular rules are going to be in an operable state. What are the control statements like? Logging definitions and so forth. Every time you wanted to vary that, you had to create yet another policy. We literally have customers that had 1000s of policies because every little variation required yet another policy that made synchronizing these things and understanding what they were doing just really untenable. So we just realized that we needed a new means of operating, and that new means of operating was basically what drew drove the creation of a network security manager. We decomposed that monolithic policy structure into three primary areas. We have a policy section itself, a scope, and then a deployment, which is really a bit of a verb. But we'll discuss about what these things all mean here. Okay, the policy piece here is the description of what will we do when we inspect traffic? How will we act on it? We have this match condition. What's the action that we're going to take? That's what an inspection rule is. There is similarly rules that are configuration. The logging destination is here. The certs are stored over there, and so forth. It's not really about inspecting traffic. It's more about the operation of the firewall instance. Okay, you can take these rules, put them into a template, or you can just make it nothing but rules, or a combination of rules and templates, and that's your policy. All right. So we have a hierarchical structure. Probably the most valuable point to this is everything here is reusable. If I've got a rule that says logging destination is this, and I want to make sure that's going to be common across all of my policies, I define that rule once, and then I reuse it across all the policies, if I need to change that logging destination, I simply change that one rule, and that change propagates out automatically across everywhere that rule is referenced. Okay, this is the big focus on how do I keep things consistent, and frankly, not have to manage n number of different unique policies and all of their permutations. Similar statement with regards to templates. So, rules, templates, they're all reusable across policies. You may have embargoed countries lists. You probably shouldn't have to keep track of that. I mean, who knows? You're in the U.S. Who knows who we're going to embargo next? But the point is, someone's going to be responsible. The governance group. Anybody here responsible for governance? I forgot to ask that question. Two of you. 303. Okay. Oh, yeah. Because you're the one guy who does everything. I forgot. Sorry. So someone has to keep track all of that, and if you're doing business in the EU, it's a different list from the U.S. It's a different list from Singapore, Japan, whatever the case might be. Why not define that once and have someone who's actually responsible for tracking that own that particular rule element? And again, it gets reused. So that is the new structure. So let's talk a little bit. We'll tell a little story about why this is all going to be relevant to you. Again, we have our four participants here. Each of them, again, they have their area of expertise. They have their areas of responsibility. Notice we got the app dev team a little bit farther over the right. I'm sorry to the gentleman who's over there, but yeah, you guys are a little bit over there on that side. But that's okay because you actually do stuff that makes the business work, right? So you are a really important guy.

**Speaker 1** (12:11)

Everybody else here is here to support you, whether they know it or not. But that's kind of the point. Each of them knows what they know. They're being held responsible for certain aspects of security. The app folks they have to build out business supporting workloads and such. They know who's the database administrator who needs to get access to this workload to be able to make sure that our data stores are operating or designed properly and such. Who's going to be responsible for actually backing things up, and so forth? You know, maybe you're using a third-party tool, a VM, or whatever the case might be, and you know who these individuals are. And then we've got, if it's going to be a internet-facing workload for customers to deal with, we've got web designers and stuff. Now, I'm not making them red because we think that they're like really far out there per se, but oftentimes they don't work for your company. They're contractors. They need access. They've got their own content management system. These are the people who are potentially kind of dialing into your space. I'm not dialing. Sorry, that's very old school. Or reaching into your space to make changes to that workload and updates. So you have to treat them. And chances are you don't know who they are. But again, our one app dev guy back there, he does. So it's very important that you get his inputs with regards to access and what's necessary for this to succeed. Okay, so having said that, each of these people are going to go off and do their contributions. They'll be building out their templates or individual rules. We got some bot lists, some names, some JA four. Anyone working with JA fours, right? Detection of encrypted. No. Okay, it's cool stuff. Anybody here using network firewall? Yes. You guys write your own Suricata rules? No, it's too nerdy. All right, I've got a soft spark for Suricata. I used to work for. I was responsible for Snort for like four or five years. So, Suricata is cool stuff. But the point is, someone's doing some really deep traffic inspection to identify traffic of interest, and our IR people, they're looking at the egress stuff. Right, the interesting things are always outbound. It's not all the noise that comes inbound so much. And of course, our app dev team, they know what does App One need to succeed. You need all of these people. Each can contribute and build their own templates or rule sets. That's the idea. Let the experts who know their space do what they need to do. So, having done that, we get our security manager. He or she assembles these templates in a priority order, and we now have a policy. And of course, as a general rule, you usually put your workload unique stuff at the top. You want to make sure that stuff works, right? Our web designers can get in. So now we have it. What do we do next? We define the scope. What is it that we're actually going to protect? So we have particular asset classes up here. So in this case, we're going to have an ALB and a CDN. We've got particular org units, particular accounts that we're going to include. There's accounts we're going to exclude. We don't necessarily need to deploy that into dev per se or whatever the case might be. But the point is, include, exclude. You've got logic there to make that happen. And then there's even you know specific assets there on this VPC that you're going to apply. So we've now defined scope. Now we deploy. What happens? We say take this policy, apply it to those targets, and we will again create the firewalls. We will put the appropriate policy on there, and then all is good. Everyone's happy. We've been working on this thing for weeks. We're going to do a deployment. Did we do it on Friday? Yeah, maybe we did it on Friday. Let's pretend you did it on Friday. Not that I recommend that, but let's just say by chance you had to do it on a Friday. We're done. We're all going to go out and have dinner together. High fives. Boom. Celebration.

**Speaker 1** (16:19)

Everything is fantastic until a few hours after that, and it turns out some of the rules that we put in there forcing traffic to a crawl. Application transactions are timing out. People are sad. Your cell phone's growing nuts. What are we going to do? So in this case, because we've got the ability to do revisions, we can roll back to a prior version of that particular template or rule set as necessary. And because we know exactly what rule is in within what template, what templates are within which policy, what policy is applied to which scope? All we have to do is make this one change here, and that gets propagated out automatically everywhere that you need to go. Okay, so that's the story. A much nicer story when previously you would have to go into each and every policy that was addressing all those environments and getting that taken care of. So, with that being done, let's talk a little bit about how you're actually going to design these policies. And there's different ways to do it. The great thing about the model we introduce is that you can operate in different manners. Okay, you can be very template driven, in which you take a look at your managed rules. You say, what's the rules that we're always using again and again and again and again and again? Put that into a common template and make sure that is going to be used and deployed with some frequency. The pieces that are unique, you maybe make unique rules associated with them, and then you appropriately apply that to scope. So, as you would imagine for any kind of hierarchical model. 

![Designing your policies: policy merge](screenshots/IMG_5750.jpg)

Alternatively, for the WAF environment, we can do merger of policies. So you might have just a basic: here is the official corporate internet-facing kind of like core rule set for that policy, and then you can say, well, here's the piece that's actually going to be unique to this particular tech stack, or this business unit, or this thing that we acquired, and it's just a little bit, you know, one-off and so forth. Network security manager will allow you to merge those policies so that you get a result in there. And again, we do apply priority to every object within the policy structure, so we can know exactly what that resulted in effective policy is. Okay, so you can design your policies, use them in different manner to get exactly what you need. But the point here is, you do need to do some thinking. So this is the bad news, guys. You do have to think. You have to do a little bit of planning. You need to think about what should be common across all these workloads. What's going to be unique for these particular targets versus others, and to design those objects appropriately. Okay. If you're an FMS user already, please don't just take what you got now and just port it over into FMS. Right. We don't want to, you know, move the garbage can from one place to the other. All right. 

![Think, plan, test](screenshots/IMG_5751.jpg)

Think, plan, test, and repeat. And with that, Ian is going to give you a much deeper dive.

**Speaker 3** (19:34)

One more thing, and Robert just mentioned those two approaches. You can do both at the same time. You don't have to do one or the other. You can definitely do a template approach for some things for application teams. You may have multiple business units. You can operate one business unit one way and one the other way. Those are the high-level models, but they do work together. We're going to see them in our demo in a bit individually. The merge, the policy merge, as well as the template model, but the models do work together. So let's get a little bit deeper on the logical resources, how they fit together, and then I'm going to try to get in the console. I prefer sitting on a console instead of PowerPoint myself. So we talked a bit about this in Network Security Manager. 

![Network Security Manager resource types](screenshots/IMG_5752.jpg)

We have five logical resources. We have rules. This is where we define our traffic inspection rules. This is WAF, firewall manager, etc. In the future, quick tangent because we haven't talked about this yet. Today we support WAF and Shield events. We announced very recently a new firewall type, automated internet firewall. It's a new mode of network firewall, and I can even say publicly, firewall manager itself and security groups are already coming as well for network security manager, but that is not what today is. So we're going to be focusing on WAF in our demo. But there is much more than simply WAF that is applicable now and in the very near future. So rules again, rules, traffic inspection, configuration, logging, default actions, whatever it is, things like that. Templates; these are the optional, but they are a way to package up rules in a pre-built order, and again, depending how you choose to operate and how you think about various types of network security, this is a helpful way to package things up to reuse them. They're not required, though. There's certain the policy merge model, for example. These are less applicable, but again, we want to be flexible because you operate how you you do and you think how you do. We don't want to make you change that to match the tool. So there's a lot of flexibility. The policies again, these are important. These are where we connect those rules and templates in order. When we have a policy and it's merging together in any form, multiple rules and traffic inspection rules, the policy order is determining the order. Most firewalls are order specific. So in WAF the priority of the policy is determining how we combine multiple policies of rules together. So if we have policy with a priority of one, the highest possible number, that's going to be the very first rule whenever that thing is in scope. Conversely, 10,000 for the lowest. For configuration items, I can, for example, say something like logging normally goes here with a very low priority, and but this one application or business unit, I need something else. I make two different policies. The higher priority, when both are in scope, the higher priority is going to apply. So I can do things like default, but still override them for things like that. So we can be creative like that. It means you know authoritatively this is exactly what's going to happen. There's no guessing. One challenge Firewall Manager had: if you had overlapping security policies, whichever one triggered first is what happened. So there were some challenges there. That has been entirely solved by this. Scopes again for those coming from Firewall Manager, this is not a new concept. A scope is that logical, repeatable thing that lets you define account IDs, organizational units, resource types, tags. We can do all of those with and, or, and not logic. Something else new is you can do configuration choices. So, for example, you can make a scope object only target public-facing scheme ALBs. So we only have a few options for config today. We're going to be adding more things to allow you to target that, and we see more coming to scope. And again, these are reusable objects that we can apply. Deployments is that part that connects it. When I take a deployment, I choose one or two policies in a scope, combine them. That's the magic of when NSM is going to go start applying policies to in scope resources across the org.

**Speaker 3** (23:15)

Another thing, just to bring out, call out, the service is AWS org aware. However, it does work in a single account. So if you want to go test it, we're going to be doing Workshop Studio events in the future. So we'll be able to play with it in there. App teams can use this themselves in addition to the org integration. So you have flexibility to either use it in an org environment if you're like that central platform team, or as an individual app team, or just like testing, for example. I think we already saw a slide of this, but just the connecting ways we have our policies. That's where we have the one or more rules. Templates are basically a logical group of rules, so it's effectively rules in a certain order. We have our scope, and we combine them to do things via that deployment mechanism. So in my demo, I'm going to show WAF because we have that's the one we have first. I have a bunch of best practices already live for this to help. We're going to walk through using Network Security Manager to deploy WAF, and we're going to do both that template model as well as a policy merge model to show the same setup and what it looks like, so you can understand which one maybe makes more sense for you. Very high level best practices guide up there. If you want to pull it. 

![Recommended AWS WAF rule order](screenshots/IMG_5753.jpg)

This is from the WAF best practices. This is more or less the order prior to things that were announced at Re Invent of WAF features and the rough order you should normally be putting them in, rule-wise. This is the default. There are reasons for it. The best practices explains why each one of these is in the order it's in. You can always change things, but you should understand why you're not following this best practice, and there are plenty of reasons that it's perfectly fine. But if you don't have a reason, you should be trying to follow this because this is what we see works extremely well for customers. Everyone got a picture that wants it. So let's look at how these policy merge or these template approaches NSM begins applying WAF best practices across multiple resources, so we have four, not just the one app teams here, and this is four different applications out there: CloudFronts, ALBs, API gateways, and we have different requirements. But some things we want to be everywhere. The numbers we see here are the policy priority. Lower number is higher priority. So across the board, order-wise, common rule set is a WAF managed rule. We want that to be first. It's part of OWASP Top 10 for Web. It's a good idea. IP reputation that is your security manager or your doing threat analysis, threat hunting, things like that. The AWS has their own provided rules. You may do your own. Those are pretty high. We want to block that early on, and a model for firewall manager and as well as network security manager to allow us to give exceptions to app teams. We can use the rule at the top in common rule set. We can identify things that are being flagged as doing cross site scripting and other things like that, and we can block them eventually. But we can grant exceptions. So the model here, which we're going to build out, allows app A, for example, to get an exception when they their app does something that looks like cross-site scripting in the body, for example, but it's not. We need to grant an exception, and we have 1000s of apps potentially. So I need a way that I can do this to all them. Some things are not supposed to go everywhere. So PHP, for example, if I'm not running PHP on an engine, I don't really want to put it there. Sometimes it's just going to be rules that don't do anything. There are cases where rules are going to conflict. They're going to look, for example, cross-site scripting, XML, upload documents. Those very frequently, for like a Word doc or PDF, can look exactly like that.

**Speaker 3** (26:39)

So we don't want to put things on places that it doesn't make sense because it can increase our risk of false positive, and every rule that's custom like that, so app or OS, and these might even be custom rules. These are just Amazon managed rules I'm talking about. We want to just apply them where they make sense via scopes, and that's down to an application. So app A needs something specific for them. This model here is common rule set checks for everything. There's a concept in WAF called a label. If you're not familiar with it, the idea is that when the rule evaluates true, I add the label, and if I don't terminate, I can use that label later on in a logical statement in our rule in the bottom to say if label is present. And the example we have here in the best practice guide is if label A is present from the top and not some exception label, I can add the exception label just for app A with that rule right there, and I can do this for up to 9,000 or so different apps before this starts having limitations, and I can have multiple exceptions per app, 9,000 or so unique applications, and we're again we're going to walk through and see this in reality. This is a subset of what it looks like. Just to understand how we apply multiple policies and we merge them together. All right. Like I said, I prefer console. Let's go. All right. So I'm going to walk through first. This is going to be the policy merge approach. They are going to be more or less doing the same effective outcome, just in a different way. We're not going to look at every single object just because they all they more have an intent. Rule wise, I'm going to pop one of these open here. IP reputation. This is an Amazon managed rule. We can see it is the latest version is one. It's doing inspection. It's defining this manage rule here. I can edit things to add more rules. I can do AI questions. So, for example, you don't have to know WAF terribly well. Please implement this rule in count mode. I can type this; it will adjust that JSON for you on the fly. You can copy that back to your IAC too. So if you're an IAC shop, this can still help you write that JSON instead of figuring it out. But this rule is simply implementing IP reputation as a rule, and on its own, it just exists. We're not doing anything with it yet. You know what? Let's do this. This is a console-side experience. I'm gonna make a snapshot of it, and I'm changing my mind. We're gonna go ahead and edit it. Come on. Let's see if the demo gods behave. Everyone, cross your fingers. Thank you. Yes, well done. So nice little delta. Red's what's going away and being replaced. This is the way you declare in WAF. I want to list the three the three rules under this manager rule group and count. I didn't have to understand WAF. I just said I wanted them in count. Saved. I now have two versions of this. I could, for example, use this to roll out the count version to dev and prod. I can promote the version that's enforcing it in dev first and make sure dev doesn't explode. We talked about making a change and going forward. I can just toggle the version between A and B to, for example, move a WAF rule from count to block, so I can safely roll back to a known configuration. This example of a WAF rule. Policies. So in the policy merge approach, we have more policies, but the logical way we can think about it as an organization is: I want common rule set for OWASP Top 10 for web deployed to every public-facing resource. I want embargoed countries deployed to everything. I want PHP deployed to my PHP apps. I can logically think of my security requirements as logical lines like that. That's what the policy merge does. So what this list is doing here is this is taking that full best practices guide and writing per line of the best practices, WAF rules, individual statements of policies. So the anti-DDoS manage rule, we want to apply this to all public-facing resources.

**Speaker 3** (30:47)

So we have a policy, we're scoping it to all of our regional or if we have it, CloudFront-related resources, and just deploying that everywhere. I don't have to come think about when a new workload or a new business unit comes up. It's already applied to everything that's in scope for this, so there's no need as new app teams are spun up, new apps are created, to think about: Is there a new app team? Do I need to onboard them to something? This just simply applies and scales out. A great example of this: Who here was responsible in some way for PHP to Shell or one of the other horrible CVE nightmares recently? Would you like to fix it in about three minutes right now and deploy it to up to 50,000 endpoints, which I actually helped a customer do? We're going to go ahead. We have a managed rule for PHP. This provided a number of rules that provided protection from PHP to shell. As an example, I'm gonna, for the sake of this, I'm gonna make a new policy. I have a policy that would make sense. I want to do WAF things. I want this to be early on. So again, low priority means it's going to come at the top of my very list. On my list, there's a concept in Network Security Manager that was taken over from Firewall Manager called Retrofit. This makes the tool IAC friendly. If I am an app team and I'm using Terraform, CloudFormation, whatever to create my own WebACLs, Retrofit does not replace theirs. It bolts on top of it, and the way it does so does not cause IAC drift. It updates a section of the WebACL that is not part of what you, as a customer, manage. So when you do a drift detection, it will not trigger as drift. A number of our firewalls do this. WAF was the first one to do it, and it does it both again. Fire manager and this PHP to shell. That's my rule. I already have a couple of scopes that make sense. So again, I have customer, dev, and prod. I am worried about prod, so I'm going to roll out right now. That was about. That was literally two or three minutes. Network security manager. If I had 10,000 ALBs, CloudFronts, etc., is rolling out. If there's not a WAF on those resources, they are getting a WebACL right now. If they have a WebACL or they're getting that new one, it has that managed rule attached to it. It has PHP to shell protection rolled out. It took you three minutes. This takes a few minutes behind the scenes. It's powered by config event driven, but this has been rolled out to an entire organization, whether you have 10 or 10,000 resources, and that's through policy drift. I'm not going back and touching multiple templates or anything like that. It just went across the board. It doesn't matter who's onboarded or not. We just went out and did this. All right, we'll show another version of it, and this is the template approach to using Network Security Manager. And again, we could combine these in certain ways, but these are the two extremes of the examples. So rule-wise, I have the exact same thing I had for my policy merge. The difference is, I have in my case two templates, and what I've done here is that best practices guide listed a number of things that I want to do that are going to count and add labels or just enforce like threat intelligence early on, and those are all set in order per the best practices guide. Again, you would customize this with whatever you'd like. The other one is doing the enforcement. So those block where there's exceptions. So we're going to enforce where those rules got labeled before. The idea is that we can space these out, so we can add exceptions for app team specific exceptions. And I'm doing a number of things like default actions and such that I just want to set unless something comes along and changes it, so it's in place. I can make versions of these templates over time. I can make versions of the rules inside of them. So what what you can do is, as Amazon Managed Rules release new versions, there's new signatures as things change.

**Speaker 3** (35:14)

You can update either the template version and or the NSM rule version, and all things referencing this template in this rule will take the new version automatically. You can pin versions too. So, for example, I can take this and in production, I'm very specific. I want to test things. So, dev is pinned, or sorry, prod is pinned to version one. I can make my latest version two use the next version, roll it out to non-prod. I can let it break things in there. App teams can tell me, "Hey, this causes a problem. I need to fix it." I can see it when I'm comfortable with it. I'm just changing a version incrementer on the production rollout because I know exactly what I deployed in dev. I'm deploying exactly that in prod. It's not a copy. I'm just incrementing the version I use, and then rollbacks the same thing. I switch the version back. I can fall back. In this model, you have fewer policies. So I have a policy per app team in this case. So app A has a policy, and they have a corresponding scope. This scope is their account. It could be their OU if they had it. Tags, whatever. However, you define app A is what the scope object is. So we have this policy and scope per app, and we have this deployment per app. It looks like it's less here. This is one app. If you had a couple 100 applications, let's say, and you had five or six exceptions, you're going to have a couple 100 policies and scopes here, and then you're going to have a couple, and you're going to have the exceptions too. On the policy merge example, we don't have policies and things per application, so whether I have 10 or 10,000 apps, I have that same number of policies and scopes. I only have new exceptions, so there's not a right or wrong way to do this. This is a how big are you? How do you logically think about it? Do you onboard applications, or is this something like we just need the organization to be fully protected, and then we're making exceptions and customizations. And again, we can combine these. We don't have to do one or the other. You may be multi-business unit too, so there may be things that you can collaborate as a central team, but let business unit A versus B consume templates you had too. So again, there's not one right or wrong way to do this. These are the patterns that we see that let you effectively decide and deploy this. But ultimately, people, process, technology. We want this to fit how you already do it, not make you rearrange things. So, I think we're a little early. Anything else, Robert? No, we

**Speaker 1** (37:32)

got plenty of time.

**Speaker 3** (37:33)

I know. Demo's isn't easy. I think we have time. Do you want to? We can do questions, I guess. We silence. We could

**Speaker 1** (37:42)

do that.

**Speaker 3** (37:43)

Yeah.

**Speaker 1** (37:43)

So, folks, we do have time for questions. Apologies to the folks over in the green section over there. I don't know how we're going to get questions from you guys or not. But could raise your hand. Do we have a microphone?

**Speaker 3** (37:59)

We can repeat,

**Speaker 1** (38:00)

or we repeat. Hopefully, we can. We're about to have a microphone.

**Speaker 3** (38:05)

Any last questions? Raise your hand. I can repeat them in the meantime when we get

**Speaker 1** (38:07)

this. I suppose we should have told you that in advance. That's okay. All right. So I'm going to start from the back here. So if we could pass that down to this gentleman, please.

**Speaker 4** (38:22)

Hi there. Yeah, just curious.

**Speaker 1** (38:29)

We need to wear these. Ah, okay. I do get to wear them. All right.

**Speaker 4** (38:35)

Now you get to feel how tight these headphones are.

**Speaker 1** (38:37)

They are tight. Thank you. Go for it.

**Speaker 4** (38:41)

So yeah, with policy or template merging, I'm just curious: how does that deal with clashes of prioritization? How does it does that come back to the user, or does it do some intelligence?

**Speaker 2** (38:53)

Yeah.

**Speaker 3** (38:54)

So you can't have policies have a unique number, and they can't overlap. So there's only going to be one policy that has priority five. When you when you configure them, you have to set something that's not already in use. If you're doing delegated admins, you can have multiple admins. You specify the priority order of the delegated admin. So you can have delegated admin A, B, and C as part of the delegation. You told me that the order top most least is C, B, A, and when we combine them, we will assemble them in the relevant order. The policy is per firewall, so you could have a shield advance and other things, and they can have the same policy priorities because they're different firewall types. But within like WAF, for example, there's only one policy priority five per delegated admin.

**Speaker 1** (39:36)

Yeah, and just just to extend that point, when we were designing this whole process in the new model. There were certain key tenets as an absolute must-have. Deterministic results was an absolute piece that we needed to focus on. So that that's a great question because now you get to go back to the dev teams and say, "Oh, someone asked about that, and yes, your design is going to work." There was another question up here, please. Yes, sir. How does this work across regions? Now I'm sad. Okay, we don't work across regions right now. We do have a goal for next year to make it work across regions. There's actually some security concerns about moving security policies across regions that we're going to have some conversations with on our appsec teams, but that absolutely is a goal, right? So, great question.

**Speaker 3** (40:26)

I did a code talk on Monday, SEC 433. A lot of it is the same as before. Like we can use CDK and Terraform to basically just iterate through the. I made a layer three construct. Basically, you just list your regions and it spits out stacks. So it is not it's it is itself regional, but we can abstract it away with some very simple code to do it. And again, what Robert talked about in the future, we'd love to make that a native thing. But today, recognize

**Speaker 1** (40:49)

yeah, recognize the need, and we do need to address it. There was someone else up here, please. No. Back to you again. You know what? I mean, these guys get to have their second, their first one first. Okay. Yes, sir.

**Speaker 3** (41:01)

I want to answer one more thing. I realized we didn't talk about something else for those of you that are using Firel Manager. Another big thing we've solved is feature parity. If you're using WAF, scope down statements, for example, have been the bane of he's the product manager. I have to talk about this service for a very long time. In addition to yourself, the way we handle this now is Network Security Manager directly reads from the downstream firewall. When a new feature for WAF is going to come up, it's going to be available. Our goal is to have it at GA of that downstream feature. Even if somehow it was missed, it takes a matter of weeks for us to onboard and upgrade to basically their model and SDK to support the feature, so there's no longer going to be this. Well, I hope it comes at some point. We're going to have them at as they launch downstream or extremely close, as in like weeks is what we're aiming. Yeah,

**Speaker 1** (41:49)

our SLA is two weeks.

**Speaker 3** (41:51)

Internal SLA, just to be clear. Internal SLA.

**Speaker 1** (41:55)

Don't quote

**Speaker 3** (41:55)

it. Don't get yourself in trouble, Robert.

**Speaker 1** (41:56)

Oh yeah, sir. Yes, sir.

**Speaker 4** (41:58)

Hello. Is this going to eventually replace Firewall Manager. Is Firewall Manager going away?

**Speaker 1** (42:03)

Firewall Manager is effectively in management stage at this point. So no more features for Firewall Manager, no more distributions to new regions per se. So yes, the AWS legal people here. Let me see. Yes, it will replace it. Exactly when requires all these internal steps.

**Speaker 4** (42:25)

So, if you have any new deployments, definitely go with Nova Scotia Manager.

**Speaker 1** (42:30)

Here's things that you need to consider. We right now don't have all the firewalls that FMS supports just yet in MSM. Okay, that will come

**Speaker 3** (42:42)

over time.

**Speaker 1** (42:43)

Okay, so hey, I haven't been here long enough to realize the things I can't say, but let's just say over time. So there's a chance that if you are going to be managing two things at once, you could be doing it both FMS and NSM. It's up to you as what you're going to be comfortable with. How

**Speaker 4** (42:59)

about different architectures for network firewall is it supported by both?

**Speaker 1** (43:05)

Ah, given the

**Speaker 4** (43:06)

new automated,

**Speaker 1** (43:07)

yeah. Given the new, do you know the full name? I

**Speaker 4** (43:11)

forgot. Automated. That's okay because it's

**Speaker 1** (43:12)

really hard. Okay, network firewall, automated internet firewall mode. Maybe you can win a beer on that, but yes. Anyhow, the answer is yes. So there was six weeks ago there was only one network firewall policy structure. Now there's about to be three. So yes, we will support all of those.

**Speaker 3** (43:37)

Something else to that question: If you're doing something and you're using Firewall Manager today, or about to, you will be able to do everything in NSM, and you could translate it. So if you want to start filling it out and rolling out, for example, WAF for some reason with FMS, you can do that. And the all the things you're doing, you could migrate over. We are working on some migration assistance components to help.

**Speaker 1** (43:58)

We didn't describe migration. It's embarrassing. Okay, but there are

**Speaker 3** (44:02)

there are some things coming. So again, if you need to start like right now, security groups, we can say that we are going to have security groups in here. That's something we can already talk about, but we can't today. So if you need to get started using Fire Manager to get started, you are not wasting your time beginning that, and at some point in the future transitioning over, we will have some native migration things to help you, and they are compatible. There are we're gonna have guides on that, so that does make sense. You don't have to wait. I would do not wait. I would say for this, unless it's really a back burner thing, like get started with what's available. But no, NSM is where like he had mentioned this is going. Yeah.

**Speaker 1** (44:34)

So embarrassing moment. We did not put up the migration method mainly because it hasn't quite shipped yet, but let me just describe the way it's going to work. If you've got a policy within FMS, we you would say I want this policy moved, as opposed to like just move everything over. I think I said it earlier, right? Don't just move everything over default. Select whichever ones do these things iteratively. You select the policy. We will make a copy of the policy. That copy moves into NSM, and it then becomes translated. Right, we're going to take out the scope piece, make a distinct scope element. We'll have the inspection pieces in their own inspection for us, the config, and so forth. Okay, those go into a draft mode. Okay, within NSM, you have either draft or published mode. Just because you've moved it has no impact on what you have operating already, right? So we are trying to make this thing as incredibly safe for you guys as as possible for for the migration. That migration tool isn't quite here yet. This is where Ian says, "Hey, Robert, you can't talk about that yet." So.
