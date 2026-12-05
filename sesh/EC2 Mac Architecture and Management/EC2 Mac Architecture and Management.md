# EC2 Mac Architecture and Management

November 30, 2026

<audio controls src="EC2 Mac Architecture and Management.mp3"></audio>

## Summary

Kyle Kroll and Caitlin, from the EC2 Mac team, explained why these hosts are not a normal cloud VM. They are bare-metal Mac minis and studios, Intel through M4 and M4 Pro: nine instance types in 13 regions. The customer manages the OS, currently GoldenGate and Tahoe. Nitro, cabled over Ethernet, HDMI, and Thunderbolt, takes management, security, and networking off the Apple silicon, so the instance keeps the neural engines and unified memory. M4 hosts add a 2 TB instance store. A customer can run up to two VMs on a host. The product was built for CI/CD.

Machine images come from EC2 Image Builder for Mac, which can test the image on a host, or from HashiCorp Packer. Two APIs matter for a fleet: one delegates volume ownership, which macOS updates need, and one changes System Integrity Protection so the TCC database can be set without a person clicking consent prompts. Scrubbing on M4 and M4 Pro is about 25 minutes, and replacing the root volume is in the same range. Ephemeral VMs on a host that stays up launch in seconds. Auto Scaling groups on host resource groups replace a host that fails a health check. Kyle advised against auto-release, because getting the capacity back is not guaranteed. Still open in the room: a date for M5, an API for dedicated-host availability, and a managed path from a build to a signed App Store package. Amazon DCV is the free graphics stream for a remote desktop, and one growing use is an agent that needs the Mac keychain.

## Transcript

**Speaker 1** (00:00)

For today, I want this to be super interactive. So, if there's anything that is top of mind that doesn't hit these points, please do let me know. Is there any burning questions on EC2 Mac at the 400 or 300 level? If you wish, don't appear to be addressed by these bullets. Anyone have any? We're going to get to that. Yes, yes,

**Speaker 2** (00:33)

it is.

**Speaker 1** (00:34)

Any other architecture or engineering questions, or like challenges that you have with your workloads today that you'd like us to include in the list of items here.

**Speaker 2** (00:44)

Can you get it to not be?

**Speaker 1** (00:46)

Can I get it

**Speaker 2** (00:47)

to not be?

**Speaker 1** (00:50)

Why don't we write it down? Yeah, we'll write it down. We'll talk at what depth we we can talk to that. Yeah. Any other burning questions? If not, I can think of one to that's top of mind here. Okay, let's go with that, and I'll use the right side here for whiteboard here in a moment. So my name is Kyle Kroll. I'm a principal solutions architect on the EC2 Mac team. I'm joined here by my colleague.

**Speaker 3** (01:25)

Hi, I'm Caitlin. I'm a principal engineer. I've been working on EC2 Mac since the beginning.

**Speaker 1** (01:32)

She's been here since the beginning, and you'll see when we launched it here shortly. 

![Agenda](screenshots/IMG_5707.jpg)

So, first slide. How many people here are managing a fleet of Macs today, either on-premises or AWS or other cloud. Philip Yan. Okay, looks like about a third of the audience. Cool. How many of those folks are managing five or more? Okay, how About 10, 100, 500. Okay, cool. Good size scale here. I've seen around five to upwards of 500. This is a 400 level session. We're going to set the stage with some high-level topics, and then we're going to open up to Q and A. So we'll talk for about 1015 minutes or so, and then we'll look for pointed questions from the audience. If you, at the end of this session, are looking for additional EC2 Mac content while you're here at Reinvent, I have three additional sessions this week. Tomorrow, Wednesday, MGM L3 daily iOS builds virtualization on EC2 Mac Tart Orchard with my colleagues here from BMW. So if you like that one, this is going to be a really fun one on Wednesday. And then we're doing two days of workshops on Thursday and Friday. Thursday 3 p.m., Friday 8 a.m. Win Crystal 5. We're going to be doing AI agents, CI/CD pipelines, EC2 Mac, hands-on Apple Silicon. So, if you want to join, please follow up. And if there's any questions I'm not able to answer today, we'll get to them on Wednesday or Thursday or Friday. So without further ado, here is the history of EC2 Mac. In 2020, we launched Mac Mini on Intel. Customers immediately said, "How about Apple Silicon?" 2021, the year following the initial launch of EC2 Mac, we shipped Apple Silicon M1 as a preview in 2021. In 2023, we added Mac Mini M2, Mac Studio, the Ultras, and additional types. And the following three years was about fleet management improvements, which Caitlin and I will get to in a little bit, and at the present we have nine instance types. We have one Intel and eight Apple Silicon variants, seven major macOS versions, including Golden Gate, which we shipped this year in record timing, and 13 AWS regions around the globe. 

![Why EC2 Mac is different](screenshots/IMG_5708.jpg)

Why is EC2 Mac different, different than, say, an on-premises workload, or on-premises fleet, or a fleet from a different cloud provider? The answer is simple: hardware and VMs. These are bare metal hosts only at AWS. We do not have a managed virtualization Solution customers choose to run VMs on top of macOS, a limit of two. And if you're curious about that, we will have time to discuss it further today. But also on Wednesday, we're going to dive in deep on VMs on macOS. Nitro system. I'm going to touch on that a bit in the in the future, but effectively it pulls the overhead off of the Apple Silicon, allows you full access to Apple Silicon while we do the management overhead externally over Thunderbolt and USB licensing and allocation. So macOS SLA dictates that a workload must be 24-hour minimum on a lease period, and it's use case specific. So the EC2 Mac product was built around CI/CD, the macOS software stack and security model, and tooling ecosystem, including things like SIP APIs that we'll touch on here in a little bit, and Amazon DCV, which is our graphic streaming application, GUI application that's free with EC2. The lifecycle behavior is a little bit different. With bare metal, you have to manage the underlying OS. Some other providers of copper silicon in the cloud manage the OS for you. This is a flip model, shared responsibility model on AWS, which should be familiar to you all, and that you manage the underlying OS, which is currently GoldenGate or macOS Tahoe. Scrubbing workflows are a little unique to AWS, and Caitlin will touch on that here in a little bit. Extended boot times a little bit longer than you would see on a machine on your desk, and so you have to kind of plan around that with at scale on EC2 Mac capacity economics. As I mentioned before, 13 regions, nine host types. 

![AWS Nitro System](screenshots/IMG_5709.jpg)

So here's the AWS Nitro system. Question from the audience earlier: Is it a real Mac? There it is. That's an M4 Mac Mini, one of our data centers, one of our latest instance types here.

**Speaker 1** (06:52)

Just south of it here on this photo, this is the Nitro system, and you can see we're connected here. Ethernet, HDMI, Thunderbolt connections there. So effectively, the Nitro offloads the security and management from the underlying hardware and underlying OS, so that customers can have full access to the chips, including the the neural engines and full access to the memory, the unified memory that's in the m4 machines and and the rest of the variants. So it just offloads the management of the machine to AWS. Amazon Machine Images. How many folks here familiar with Amazon Machine Images, which we call AMIs internally, or AMIs. Okay, great. So, same experience that you would see on building Linux or Windows AMIs, and we can touch. I'm going to whiteboard here in a little bit on some of the complexities around managing AMIs on AWS, but allows you to define your dependencies. So at boot, your machine's ready to go faster. You're not running through Xcode installers. You're not running through, you know, brew upgrade update. You're not, you know, reaching out to the public web at runtime to capture all the depths required for your build. You can prepackage those, create a machine image on a regular cadence and test it. The building is most commonly done with either EC2 Image Builder for Mac, which is a relatively new offering from AWS. The Stalwart or the you know the launch partner was HashiCorp Packer. HashiCorp Packer is a great tool. I see customers commonly choose Packer over EC2 Image Builder when they're a Terraform shop and they're familiar with the HashiCorp DSL. So EC2 Image Builder is interesting in that it has baked in tests, which HashiCorp Packer does not. You can write your own, but on the EC2 Image Builder front, it's got a the ability to build your AMI and then deploy it to a Mac host, run your test suite, thumbs up, thumbs down, and allow you to advance it into higher levels into production. Validation just covered that one. Okay, next slide for Caitlin here.

**Speaker 3** (09:24)

Thanks. Yeah, so how many of you have seen consent prompts? Everyone, yeah, consent prompts are great. Once on your personal device, you get to choose what apps have access to and what you don't. Over on a remote device, that makes your life difficult. You cannot click on these buttons when you're not in front of the computer. So last year we introduced two new APIs that allow everyone to control the security stance of their Mac. You can delegate volume ownership or change the system integrity protection settings. When you change system integrity protection, we also refer to a SIP for short. When you change the SIP settings, you can do things like modify the trust consent and control database, the TCC database that governs all of those consent prompts, and you can do it remotely and programmatically with your workflows And automation, and we use those APIs to make our AMI build faster. So I don't know if you all noticed, but we're really proud of this. We released macOS 27 in nine days, and that was largely due to changing the way we built AMIs. We use those both of those APIs to delegate volume ownership, so we can install macOS programmatically, and also to change the TCC settings, so that we can modify the TCC settings within the AMIs, so that they work correctly for you. And then something that's that I care about a lot is scrubbing, and if you were given the opportunity to skip scrubbing, would you choose to do that?

**Speaker 1** (11:10)

Show of show of hands. Yeah.

**Speaker 3** (11:13)

Yeah, it takes a long time. It's taken a long time since we released EC2 Mac. So scrubbing is fantastic because it sanitizes the Mac for you and configures it for your use when you launch another instance. But it takes hours, and that's a long time for everyone. We made scrubbing a lot faster recently on M4 and M4 Pro. Scrubbing now takes 25 minutes if you don't need it, or like Mac doesn't need our firmware update, so you will be able to see these things come back to you a lot faster. So you don't have to pick between having your host recycled more quickly or having it be clean for your use. And I'll open it up to questions. Yes.

**Speaker 2** (12:20)

One's less stupid. You said the original use cases for EC2 Mac were CIC pipelines. Are there a lot of customers using it as actual virtual desktop? We come from the media and entertainment space where adverts want to use Macs and want to use that in their both in the cloud and on-prem as both their source and. do

**Speaker 1** (12:49)

see customers using ECG Mac for VDI. Yes, SLA suggests that it should be for developer use cases. So we leave that up to our customers to interpret the SLA on their own and determine if it meets their requirements, but we do see customers using EC2 Mac for VDI, and we've actually invested in that most recently with Amazon DCV. So DCV is the streaming protocol built by Amazon, and it's free as long as you run it on an EC2 product. You can also run it in your own data center as well, but yeah, that that's our commitment to VDI to help support those use cases.

**Speaker 2** (13:24)

Yeah, then is it still 24-hour minimum instance times?

**Speaker 4** (13:29)

Yes,

**Speaker 1** (13:29)

yeah, 24-hour minimum post allocation, but you can run as many instances, launch and terminate as many instances as you want in that 24-hour time

**Speaker 2** (13:38)

frame. We're paying for

**Speaker 1** (13:39)

you're paying for 24 hours, yeah, yan, yep, built by the second 24-hour minimum.

**Speaker 2** (13:46)

Okay.

**Speaker 3** (13:54)

Say more about the framework for sit management. Yeah. Yeah. So there are essentially two APIs, two APIs that we introduce: one is for delegating volume ownership, which you need if you're updating macOS, and one is to modify the SIP settings. SIP is broken down, I think, into seven different settings. You can either enable it, disable it, or set custom settings. Typically, we see people just enable or more more often disable SIP, but you can also break it down by settings. So the API allows you to configure: Do I want it disabled? Do I want it like any of these seven settings set to enable or disable? And then you provide it with administrator username and password for your root volume, and it will configure the SIP settings for you.

**Speaker 5** (14:43)

Yeah. So the SIP

**Speaker 3** (14:50)

settings are tied explicitly between like the MAC and the boot volume. So it's a it's a pair. The MAC needs to be running your boot volume. It has like a record of all of the volume configurations for itself, and so the API works by interacting with the Nitro controller to interact with the Mac to set up these settings for your specific volume on the Mac.

**Speaker 1** (15:19)

It's a write to the DB. Yeah.

**Speaker 6** (15:22)

Are those APIs open sourced or

**Speaker 3** (15:26)

open sourced in what way? Like the the API inputs and outputs are available in the documentation.

**Speaker 6** (15:34)

Like because for example, like I use this system, so package manager called Nix. There's like a specific implementation for for for Nakas, which is called Nix Darwin, and I think like they could actually it's open source, of course, and they could actually use those same APIs to guide them to actually get into the internal configurations of the machine and being able to to also manage to do those things in actual.

**Speaker 3** (16:09)

APIs that we have specifically are just designed to work with the microsystem. However, you could take those same inputs and outputs and use them anywhere.

**Speaker 1** (16:20)

They're effectively wrappers around what's available in commercial level macOS. So I think a question earlier was, you know, is it a real Mac? It is a consumer level Mac. We make we rack it. We connect it to the Nitro system. It boots on Mac OS. So the APIs, the AWS APIs, are wrappers around what you could natively do with macOS on your personal machine.

**Speaker 7** (16:46)

this scrub available now, and does he need to be on a new OS, or can he be backwards available?

**Speaker 3** (16:54)

Yeah, so it's available now. Sorry, you're asking about the new scrubbing that takes. Yeah, yeah, because one of those

**Speaker 7** (16:59)

lights hit zoom. Yeah,

**Speaker 3** (17:01)

yeah, it's available now on M4 and M4 Pro. It will be available on all Apple Silicon instance sizes in the near future.

**Speaker 7** (17:09)

Can you say this in about 25 minutes now? Yep.

**Speaker 3** (17:12)

And during that, as an errata thing, during that 25 minutes, your instance will show as terminating. The dedicated host itself never goes in the pending. So when your instance is done terminating, you can just launch a new instance, and you don't have to kind of wait for that pending time. But when a firmware update is is needed, kind of we're getting to this shorter time by cutting out firmware updates. When firmware updates are needed, it still needs kind of that longer downtime.

**Speaker 1** (17:38)

Question about your workload: Is scrubbing reducing the effectiveness or efficiency of your fleet today? You have a fixed size. Maybe you could tell us a little bit more about your workload.

**Speaker 7** (17:48)

So sometimes we deploy like about 100 VMs at that time, and sometimes you ask West Dude doesn't have availability. So on the Jenkins pipeline, it goes through and it fails midway because we don't have enough, and like some of them still scrubbing, and that's when we run into a lot of issues. My second question would be: Do we have an API to see availability for dedicated hosts for EC2s?

**Speaker 1** (18:15)

Not today. Not today on that one. On your First point though, are they scrubbing between builds? So it's a it's a instantiation of macOS. So an instance launch per build and then determination. Yeah, usually like whenever we cycle, we tend to scrub them first and then release them. And then usually we don't like to realize them because it takes so long and sometimes we can't really find dedicated objects that we can allocate them,

**Speaker 7** (18:44)

and then the jobs keeps failing, and we keep trying. And yeah, like if if the scrubbing is faster, then we can probably just put a timeout period like a little bit longer.

**Speaker 1** (18:55)

There's a few alternate solutions here. You can just do what's called replace three volume, which is even lower than 25 minutes generally, so you can replace the underlying root volume instead of initiating a scrubbing workflow by terminating the

**Speaker 3** (19:11)

instance. I would like to interject one thing. Yeah. At this point in time, the with a faster scrubbing, instance termination and replace group volume actually take about the same amount of time. It will take like 25 minutes. So either either way you want to go, it will take about the same amount of time.

**Speaker 1** (19:28)

And alternatively, you can spin up and spin down VMs. We're going to talk about it more on Wednesday. But what I'm seeing customers do today is launching ephemeral VMs, do their build, wipe them, replace them. A VM launch is in the order of single-digit seconds to get a VM up and running. You avoid the scrubbing workflow for that cadence that you mentioned. You'd still probably go through some scrubbing workflows as you're upgrading the underlying AMI, or you're running RVR, or like if you were to terminate the instance, maybe on a weekly schedule or security patches or otherwise, but you would reduce that time to readiness by leaving the host up longer and then swapping VMs more efficiently. So I'd love to talk to you more about that if you you'd like to.

**Speaker 7** (20:16)

Do we have an ETA for MITs?

**Speaker 1** (20:18)

ETA for what?

**Speaker 7** (20:19)

MITs.

**Speaker 1** (20:26)

Do we have an ETA for M5s?

**Speaker 3** (20:30)

I would stay tuned to EC2 announcements, which will come

**Speaker 1** (20:34)

correctly. There you go, and more updates from the EC2 team.

**Speaker 8** (20:45)

You showed in your chart getting the new OSs supported. I know there was a lot of changes in Tahoe. I know we were affected the systems we sell. Did that really the hard work you had to put into Tahoe make the Golden Gate deployment faster? Can you speak to some of the challenges you might face implementing macOSs in this security neighborhood.

**Speaker 3** (21:07)

Yeah, I think kind of two things allowed for us to do this more quickly. First of all, we we did change our AMI build so that we can build AMIs in hours and iterate really quickly. So that's one thing. But also, this allows us to do beta testing more easily, faster. So we were able to test all the betas of macOS 27 GoldenGate, so that we were able to communicate with Apple about problems that we were having during the beta testing, so that they could fix them or we could work around them. So that by the time they actually released, we were able to release it right away. And the kind of nine days that you see there is not so much the Omni build itself, but the fact that we need to qualify and roll out the firmware. So that takes up a period of time. Yeah.

**Speaker 2** (21:58)

What exactly? What exact parts is offloaded to Nitro? What what is

**Speaker 3** (22:06)

Sure. I guess the nitro interacts with the mac in two ways. The first is that it provides storage and networking. So the EBS volumes that you use for your root volumes or secondary volumes if you have them, and then the networking ENA Elastic Networking Adapter that your ENIs use to get networking. It also facilitates all the workflows that you run, so launching instances, terminating instances, replacing volumes, then the SIP API or sorry security modification APIs that we discussed earlier, so it's doing kind of all of that on your behalf, so that when you get the your instance to come online, it's just a Mac in the cloud that you can access with like the NA.

**Speaker 2** (22:51)

Sure, sure. And is is you said the boot volume itself needs to be running internally to the Mac, but the other bubbles can be EBS volumes.

**Speaker 3** (23:05)

Yeah. So Mac computers are kind of interesting within EC2 because they are computers. Like we we actually put Mac computers in our servers, and Mac computers assume that they are operating kind of on your desk in front of you. They all have built-in storage volumes. Those storage volumes need to be present within the Mac. You cannot remove them, or the Mac stops working. So that's why we have kind of this firmware update. It's not just updating the firmware; it's also updating the Mac OS that resides on the Mac itself. And Mac OS always needs to reside on the Mac in order for you to boot from EBS volumes, so really roundabout answering your question.

**Speaker 2** (23:47)

So it is actually booting off an EBS volume, not off internal storage. Yeah.

**Speaker 3** (23:51)

So the internal storage, yeah, the internal storage is just kind of a bootloader to get your EBS storage to boot. Kind of Another fun errata about EC2 Mac or Mac in general is that they don't automatically boot from external storage volumes. They want to boot from that internal disk, and so you need to jump through a lot of hoops in order to get it to boot from an EBS volume, and that's part of what the Nitro card or the Nitro system does that a lot.

**Speaker 2** (24:22)

You get a multiple AMIs, multiple VM instances spun down because they are just EBS volumes, and then boot off of them. I mean, what is the scrubbing then doing if your actual boot is on an EBS level that you wouldn't want to scrub? It's cleaning the MAC

**Speaker 3** (24:40)

itself, so you're you're booting from the Mac. That Mac has internal storage, so the scrubbing workflow, like is sanitizing that Mac, also updating its firmware to make sure that you can launch your next Ami, and it configures it for use in EC two because by default Mac OS is not designed to work with EC2.

**Speaker 5** (25:02)

Yeah.

**Speaker 1** (25:02)

While we're talking disk, why don't we touch on Instant Store?

**Speaker 3** (25:06)

Sure. Yeah. The new instances, the M4, M4 Pro, have Instance Store attached, was like kind of a secondary volume that you can use on your instance. Scratch

**Speaker 1** (25:19)

high-performance scratch disk for CI. Yeah, it's directly attached. No, it's an external NVMe that's attached externally, but offered free on M4 and 4 Pro, and we plan to support that in future generations as well. So customers will commonly have these high performance or high certain SLAs or performance expectations on premises, they bring it to EC2 Mac, they run it over the network in the EBS, and they say, "Hey, how do I tune this? How do I get this to be more performant?" Instance store is the answer. Yep, it's a two terabyte directly attached. Two terabyte. Yep. Question over here.

**Speaker 6** (25:58)

Like, what use cases actually drive consumers to to using Microsoft because like like Yan, like Mac has so many limitations, so much more expensive compared to the next. Like from my perspective, I manage a ACI, so like what I decided when I started experimenting with this because we started to build macros app was I want to cross compile as much as I can. Like I prefer staying on Rust or a language that provides cross compiling capability, so I can test as much, build as much on Linux, stay on the Linux side, and then just like building the executor for macros and leaving my CI.

**Speaker 1** (26:57)

iOS, macOS, great question. iOS, macOS, VisionOS, iPadOS, all the various operating systems provided by Apple require applications to be built and signed on Apple hardware and macOS. Now, what you alluded to earlier, I've seen customers that are doing some of the lifting that are that would typically be found on a Mac exclusively, some of that build lifting off of a Mac. It's against the terms of service, but customers are building artifacts that don't require Xcode build, and they can build them on Linux or Windows, which would be a weird thing as well. But non-Mac OS for some parts of the build, but effectively you must code sign on Mac, and before you ship it to the Apple App Store. Yeah, good question. But also more emergent use case is AI agents that are running on macOS. So computer using agents for developing software primarily. So think of an entire macOS tool chain that you use as a Mac developer, Xcode, maybe Flutter. I don't know whatever variants you might be using. If it's not supported on Windows or not supported on Linux, you're going to need a Mac to do it. And for instance, like Mac Keychain, you can, as a computer-using agent, you can access the keychain, which might have all your credentials for various services, Amazon Shopping, etc. So, yeah, that's why people are using Max. Cycle testing.

**Speaker 5** (28:37)

Yeah, like the product

**Speaker 1** (28:39)

cycle. Okay. Mac OS or are these iOS apps or macOS apps? Mac OS apps. Okay, yeah. So not just for build and sign, but also for testing apps, simulating customer environments. You can launch an EC2 Mac instance, run your Mac OS app on there, grab screenshots and use that. Feed that into an agent to determine if there's any regressions in the GUI, things of that nature. So, not just for CI/CD, but that's primarily like why we launched the product, the bread and butter. Excuse me, and that's how we use it internally as well at Amazon.

**Speaker 9** (29:19)

So, how much like issues were introduced when you were starting to build out the the Nitro system? Because one of the things we saw when we started using a lot of the EC two dedicated systems was that the underlying hardware would all of a sudden kind of degrade. Is what you see from a user perspective, but I assume that's probably a bit of like disassociation from maybe the hypervisor to the actual like node inside the server was that a big complication that you guys had over time? Because I've definitely seen improvements on that end also, so I haven't seen like as much of the underlying hardware kind of like needing to be like you know terminated and reassigned kind of a thing. Just curious.

**Speaker 3** (30:03)

I guess two things. The Mac hosts are all bare metal, so there is no hypervisor, which is kind of fun and different for everyone because hypervisors make things super fast. You can launch instances really fast, and on these takes you know five five to 10 minutes. For the second question, like about issues with the Nitro system and the Mac kind of integrating together, and how it's changed over time, it was incredibly difficult to integrate these things with the the Nitro system. There, you know, third-party devices we do not have control of them or their firmware, and so Apple updates can break the Nitro system in unexpected ways. Like that interaction can break, and so we've gotten better over time. Like as we've dealt with these systems and different Mac computers at like beta testing to make sure that doesn't catch us by surprise. Also, working with Apple to ensure that these issues are addressed.

**Speaker 10** (31:09)

Is there ever any potential in future for it to be a managed service to just provide what you want shipped to the App Store? You know, at the end, if that's the use case that most people are doing this for, you know you assume there's partnership with AWS and Apple here. Could it be a button that be clicked and it just does all the Xcode magic and sign all the keys or whatever?

**Speaker 1** (31:32)

Could be the closest thing we have today is Code Build for Mac. Are you familiar with the Code Suite and Code Pipeline and Code Build? Effectively, yeah. The co-built team manages the AMI. You can bring a custom machine image as well, and you can offload some of the management of EC2 Mac to that product. Yeah. Okay.

**Speaker 10** (31:53)

We're probably still scripting some kind of.

**Speaker 1** (31:56)

You're still going to write some confirmation, you know, or Terraform, but I hear what you're saying. So, kind of an easy button. Here's my input. My out, my expected output is a signed EPA, and that's what I'm looking for. Yeah, I'll take that as feedback to the team. We've talked about various different products. We're always looking and listening to customers on how we can continue to abstract and build innovations on top of macOS. But is there anything else you'd like to add to that one? Okay. Yep. Question back there.

**Speaker 4** (32:26)

Yeah. Going back to some of the virtualization opportunities you mentioned earlier, I haven't touched this in like 12 to 18 months. But when we were initially looking at that kind of through part and orchard, I know there were some licensing concerns and potential additional costs. Some of that has that changed in. Absolutely has. Yeah,

**Speaker 1** (32:45)

OpenAI acquired Sirius Labs in April. I believe it was March or April, Q1, Q2 of this year. They've since gone away with the fees, so it's free now. Yep. You want to take a look at the licensing change. If you go to their the repo for both tortured and art, and my colleagues here from BMW will be speaking at at length on Wednesday. So please, if you want more on that, please join the Wednesday session. But effectively, you go to GitHub, look at the Tartan Orchard, look at the recent commit history, look at the license, and you'll see the change there. Take that to your legal. Ask them if that's going to be okay for you to implement. The fees are gone now. Yeah, it's free at a certain scale. Yeah.

**Speaker 11** (33:25)

Sure. So, what do you think is the learning curve for testing from hacker to image builder? So, we are currently providing our AMIs, and it seems like a good solution.

**Speaker 1** (33:54)

I think I haven't tested this out yet with Claude code. I think you could say take this Terraform and port it to ECG Image Builder. The DSL is going to look a little different. It's going to be you know difficult to grok like on first pass, and then deploy it to AWS and watch it in the console or study it through the CLI. And I think the learning curve is pretty pretty short. If you were to to use a modern coding agent to do the port for you, you could handwrite it if you want to learn, or you could you know flip through it in the console. Yeah. What does your test suite look like today? Once you've built a machine image, how do you validate it?

**Speaker 11** (34:36)

Currently, we have some mesh suiting, making sure that we install software stuff is valid. Because it's the most flimsy part of our.

**Speaker 1** (35:11)

Cool. The latest managed version of Image Builder for Mac should be Golden Gate as of this week. Last week it was Tahoe. You could still bring your own AMI or define Golden Gate as your build base image for for building. But the team was just adding Golden Gate support, so it should be available in the console now.

**Speaker 3** (35:37)

One last like plug for Image Builders. We use Image Builder to make our own amis. It's incredibly flexible, so you can have it do any any number of things,

**Speaker 1** (35:48)

including a long wait during reboots, right?

**Speaker 3** (35:51)

Yep. So, like when you're orchestrating the SIP disablement, we orchestrate a SIP disablement flow during our builds, and you can have Image Builder sit there and wait for that to happen and finish. You can

**Speaker 5** (36:08)

move on. Yeah. Isn't there a better way? And like, what insights do you have into like how Apple does it? What do they have that the rest of us?

**Speaker 1** (36:32)

I can't comment on what they're doing that they haven't publicly released. But you're right; you're hitting on challenges that to take a consumer hardware device and scale it to Amazon scale, there's quite a bit of challenges there. We do have a partnership with them. We do, you know, innovate together, as evidenced by you know last year they were on stage talking about our Silicon. I think the previous year as well, they were here at Green Bay. Apple was here, so we do joint innovate together. It's something that's of interest to us as well, but I can't comment on you know what they're doing internally with Apple Silicon. Anything else you want to add on that one? But what you're getting at is like some specific hardware that would be for a data center, data center. Yeah, the the level of depth I have on that is similar to your ability to check on the public web. I've seen some of their rumored stuff, but yeah, there's nothing else I can share on that at this time. Any chances or anything coming in the future of decreasing the 24-hour minimum? Good question. The closest thing I've seen to that is macOS 27 Golden Gate had a change to the SLA for the first time since EC two Mac was launched. It's not a big change, but effectively they have caveated the terms, including the 24-hour, with a statement unless otherwise negotiated with Apple directly in writing. What that allows for, and I'm not a lawyer, but my interpretation of it, our internal discussions about it, what that allows for is customers that consume macOS to build special relationships with Apple on their own, and you know make special enhancements to that. But from an AWS product, we adhere to the SLA, and we provide you know for the use cases outlined in the SLA, and our product is built around 24 hour minimum.

**Speaker 2** (38:42)

You mentioned there are other providers that provide the operating system as well as part of their service. Is that does AWS not provide the OS because that's not part of the SLA, or they could but they don't?

**Speaker 1** (38:58)

It's the shared responsibility model. We generally don't manage

**Speaker 2** (39:01)

service. It's not limitation of.

**Speaker 1** (39:04)

It's not an SLA limitation. It's just the way that AWS is structured as a, and specifically EC2 as a product. We provide the hardware, the security, the physical security, the networking, customers' responsibilities to manage the underlying OS. We do have managed products like workspaces or, you know things of that nature. We don't have a managed OS entirely product from AWS except for Code Build. We do manage underlying OS and Palmies on that front. But some of the other cloud providers, if you will, of Max also just provide you you know SSH credentials and then they own the security patching and everything on the OSI. We have a fundamental difference in the way we provide that product. Really great questions so far. I put a bullet up here to talk about some scrubbing alternatives. I mentioned kind of some of that there, and specifically around root volume replacement, which Caitlin pointed out. Similar time, if you want to cut that down even further, I've seen customers use scripts in between builds. Sometimes we call that a dirty build, where you you know run your Xcode build. You you sign it and you ship it to the App Store, and then you just run a script to clean out that directory with all the artifacts that were built. Sometimes that's not great from a repeatable perspective. It's not like the best DevOps practice, but customers sometimes do that. That's their own choosing. But the most innovative customer workloads that I'm seeing on EC2 Mac are on VMs. Quick spin up. You can have two VMs for host. That's a Apple-imposed limitation, not an AWS limitation. But you can run two VMs simultaneously on a Mac, and you can have parallel builds going on those two VMs. Terminate, replace while the other one's still running. So VMs is definitely where people are headed with these ephemeral workloads that require, you know, a sanitized build environment. Yan questions? We do have auto scaling. Yeah, that that's a first class citizen as part of the EC two product. So I can speak to ASGs for a moment. So on the EC2 Mac front, you have these two concepts. You've got a dedicated host, which is a physical Mac Mini or Mac Studio in the data center, and when you allocate that dedicated host to your AWS account, that's when the billing starts. And then on top of that is an instance, and folks familiar with Linux instances would know that they're virtualized on the Mac front. We're not doing that, so when you launch an instance, it's effectively an instantiation of macOS. So you're saying, "Hey, AWS control plane, I want this flavor of macOS, whether it's you know GoldenGate or Tahoe, I want this version, or a custom machine image that boots up. That's an instance. It's a running version, a running instantiation of macOS. So from there, you've got what's called host resource groups. Host resource groups are what is basically a box or a bucket of dedicated hosts. So let's say you've got a fleet for dev, fleet for stage, fleet for prod, they could either be split across accounts. That's generally best practice. You've got you know an environment per an account per environment. But let's say for this example, you're using one account. You could have a dev bucket of say five hosts, dedicated hosts, stage bucket of five max, and then prod of say 50. And from those host resource groups, you can attach an auto scaling group to it. And so, an auto scaling group takes that as an input. The host resource group, where do I put the workload? So, if it's a dev auto scaling group, workload goes to the dev host resource group, which is a set of max. And then you have a launch template, which defines. This is all part of the ASG overflow. You have a launch template that defines what what machine image, how big is the EBS volume or boot volume rather. Things like you know security controls, IAM role attached. You know all the different configurations you find on EC2. You define that in a launch template, and then you tell it how many of those you want in the auto scaling group. What's neat or helpful about the ASGs auto scaling groups on EC2 is that they will manage the instance lifecycle.

**Speaker 1** (43:32)

So you you define all that and you say I want five, and ASG will either allocate the hosts or launch instances on the hosts you already have in the host resource group. That's another configuration in the host resource group to auto allocate an auto release on your behalf. We generally advise customers to turn off the auto release because of the capacity constraints. So customers have specific SLAs and they have specific requirements around you know execution times for their builds, they want a certain fleet size, so they'll keep the hosts and they'll allow the scrubbing workflow and launch instances back on it. Does that answer your question? Yes. Yeah. So we do have auto scaling groups, and that's kind of a you know two minute overview of how they operate. Yeah. There's some blog posts out there and additional documentation on our website about auto scaling with EC2 Mac, but I commonly frame this with my customers around ASGs or auto scaling groups for resiliency, not necessarily for scale in, scale out based on work workload or load system load rather, so that if a host is running a certain version of macOS and then the workload that's on that macOS causes, like say, the disk to fill, and it becomes inaccessible. Health checks start failing. That instance gets terminated. Underlying host gets scrubbed. ASG puts another instance on it. Any other questions on these two back front? Okay, we touched on these two. We got about 14 minutes left. I think I'll give you guys some time back if there are no further questions.
