# CMP403 — Automating macOS at scale: AMI build, TCC, and provisioning on EC2 Mac

**Level:** 400 – Expert
**Type:** Chalk talk
**Topic:** Cloud Operations, Compute. Areas of interest on the session page: Amazon Builds on AWS, DevOps, Well-Architected Framework.
**Event:** AWS re:Invent 2026, November 30 – December 4, Las Vegas
**When:** Monday, November 30, 2026, 10:00 AM Pacific, 60 minutes
**Where:** MGM Grand, Level 3, Room 350
**Speakers:** Kyle Krall, Caitlin Rawlins

From the app on Monday, November 30, 2026, at 9:49 AM Pacific: the seat was reserved.

> Automating macOS in the cloud brings challenges Linux and Windows don't. Going from a fresh EC2 Mac instance to a production-ready fleet means clearing non-obvious hurdles: building AMIs with EC2 Image Builder and Packer, pre-approving TCC permissions, bootstrapping Systems Manager, and working with Apple's security model. In this interactive chalk talk, we'll walk through the real friction points teams hit: image pipelines, the TCC dialog problem, remote access, MDM enrollment, and fleet provisioning. Bring your toughest macOS automation questions; most of the session is open Q&A.

The talk is not published. These notes are the public Image Builder and EC2 Mac limits the abstract's scaling question runs into. The question for this note: can 100 image pipelines run at once, and does that help an SRE whose fleet is not Macs.

## Two quotas, and they are not the same thing

A pipeline is the saved definition. A build is one run of it. Image Builder counts them separately, per account, per Region. Both quotas are adjustable. Source: [EC2 Image Builder endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html).

| Quota | Default | What 100 means |
| --- | --- | --- |
| Image pipelines | 75 | One hundred pipeline objects is over the default. `CreateImagePipeline` fails with `ServiceQuotaExceededException` until the quota is raised. |
| Concurrent builds | 100 | One hundred builds in progress is the default ceiling. The 101st build in that Region hits the same quota error. |

So 100 pipelines running together is the concurrent-build cap, and it is allowed on a default account. One hundred pipeline definitions is not, until you raise the pipeline quota. A pipeline with no schedule only runs when you call `StartImagePipelineExecution`. That call creates the image resource and queues that build. It does not raise the concurrent-build cap. [StartImagePipelineExecution](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_StartImagePipelineExecution.html).

Distribution is a third cap. One distribution configuration can copy an AMI to 50 target accounts at once, also adjustable.

## macOS spends the cap on Dedicated Hosts

The concurrent-build quota is shared by Linux, Windows, and macOS. A macOS build cannot use a normal instance. Each EC2 Mac instance is one bare-metal instance on its own Dedicated Host, and the host is the thing you pay for. The instance has no separate charge. The host has a 24-hour minimum allocation, then it can be released. [EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html), [Mac FAQ](https://aws.amazon.com/ec2/instance-types/mac/faqs/).

One hundred macOS builds at once means one hundred Mac Dedicated Hosts allocated in that Region, for at least 24 hours each, even when the AMI build itself finishes in a couple of hours. The default quota for every Mac host family is 0, and it is adjustable: `Running Dedicated mac1 Hosts`, `mac2`, `mac2-m2`, `mac2-m2pro`, `mac2-m1ultra`, `mac-m4`, `mac-m4pro`, `mac-m4max`, `mac-m3ultra`. [EC2 instance type quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html).

Image Builder will not allocate that host for you. The infrastructure configuration has to set tenancy to `host`, and the instance type has to be one the host supports. Auto-placement can pick an already allocated host. A host id pins the build to one machine, which caps that pipeline at one build at a time. [Infrastructure configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/create-infra-config.html).

```json
{
  "name": "macos-infra-config-auto-placement",
  "instanceProfileName": "EC2InstanceProfileForImageBuilder",
  "instanceTypes": ["mac1.metal", "mac2.metal"],
  "placement": { "tenancy": "host" }
}
```

The Apple license allows up to two additional macOS copies in virtual machines on a Mac you already run. That is guest density on one host. It is not two Image Builder builds per host. Image Builder launches the EC2 Mac instance, and that instance is one per host.

## When this is worth it

EC2 Mac is the build and test fleet for software that only runs on Apple hardware: Xcode, iOS and macOS signing, notarization, a Mac golden image, MDM enrollment, TCC prompts. Image Builder for macOS is the pipeline for that AMI, in the Regions where the Mac instance type exists. You pay for host time, 24 hours minimum per allocation, and Image Builder itself adds no fee. [macOS in Image Builder](https://aws.amazon.com/blogs/aws/ec2-image-builder-now-supports-building-and-testing-macos-images/).

A Linux or Windows service fleet does not get faster, cheaper, or safer by adding Mac hosts. Those builds already fit in the 100 concurrent-build quota on ordinary instances, with no Dedicated Host and no 24-hour floor. The Mac path is a separate pool: request the host quota for the family you will actually launch, keep the host for the day, and run sequential AMI builds on it. One hundred parallel Mac pipelines is one hundred host-days.

## The other friction the abstract names

TCC dialogs block unattended setup. Changing the TCC database without a person at the screen requires System Integrity Protection to be off. EC2 Mac exposes SIP configuration through the API. Systems Manager and a remote desktop agent such as DCV belong in the AMI, because a fresh macOS AMI has neither. [DCV on EC2 Mac](https://aws.amazon.com/blogs/desktop-and-application-streaming/enabling-remote-macos-development-with-amazon-ec2-mac-and-amazon-dcv/).

A published fleet that does this at scale is Cognition's Devin macOS hosts: one Dedicated Host per Mac, 24-hour minimum, and two guest VMs per host under the Apple license, across six Regions. That is session density on a standing fleet, not 100 Image Builder pipelines. [Cognition on EC2 Mac](https://aws.amazon.com/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/).

## Read next

1. [Image Builder quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html)
2. [Infrastructure configuration, macOS placement](https://docs.aws.amazon.com/imagebuilder/latest/userguide/create-infra-config.html)
3. [EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html) and the [Dedicated Host quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html)
4. [Image Builder macOS announcement](https://aws.amazon.com/blogs/aws/ec2-image-builder-now-supports-building-and-testing-macos-images/)
5. [Cognition's EC2 Mac fleet](https://aws.amazon.com/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/)
