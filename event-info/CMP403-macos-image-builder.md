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

The recording is not published. From the room on Monday, November 30, 2026, about 10:04 AM Pacific: the 400-level point was iOS builds on EC2, so iOS app testing runs this way, and there are 9 instance types.

## From the room

iOS build and test is the workload. [EC2 Mac](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html) is for developing, building, testing, and signing apps for iPhone, iPad, Mac, Vision Pro, Apple Watch, Apple TV, and Safari. On the host that means Xcode: compile, `codesign`, notarize, and the iOS Simulator. A physical iPhone is still a device in a lab. Camera, Bluetooth, cellular, and on-device push are not one of these nine hosts.

Nine instance types, one instance per Dedicated Host. Specs are the [EC2 Mac page](https://aws.amazon.com/ec2/instance-types/mac/). N. Virginia on-demand host rates are the AWS Dedicated Host price list. Every allocation has the 24-hour floor.

| Instance | Chip | CPU cores | Memory | N. Virginia host rate | 24-hour floor |
| --- | --- | --- | --- | --- | --- |
| `mac1.metal` | Intel Core i7 | 6 | 32 GB | $1.083 | $25.99 |
| `mac2.metal` | M1 | 8 | 16 GB | $0.65 | $15.60 |
| `mac2-m2.metal` | M2 | 8 | 24 GB | $0.878 | $21.07 |
| `mac2-m2pro.metal` | M2 Pro | 12 | 32 GB | $1.56 | $37.44 |
| `mac2-m1ultra.metal` | M1 Ultra | 20 | 128 GB | $5.00 | $120.00 |
| `mac-m4.metal` | M4 | 10 | 24 GB | $1.23 | $29.52 |
| `mac-m4pro.metal` | M4 Pro | 14 | 48 GB | $1.97 | $47.28 |
| `mac-m4max.metal` | M4 Max | 16 | 128 GB | $6.25 | $150.00 |
| `mac-m3ultra.metal` | M3 Ultra | 28 | 256 GB | $12.50 | $300.00 |

`mac1.metal` is the Intel host. The other eight are Apple silicon, which is the hardware current iOS device builds target. Not every type is in every Region, and each family's running-host quota still starts at 0.

The earlier question still stands under this: can 100 image pipelines run at once, and does a Mac host help an SRE whose fleet is not Macs.

From the room, same morning: it is unknown whether Bank of America outsources the iOS build. Public sources say the consumer app is built inside the bank, with employees and contractors, not handed to one vendor. A 2022 Celent case study says the unified mobile app was created internally with proprietary technology. Bank of America iOS engineers describe shipping the consumer app. A 2026 Global Business Services posting in India is for an iOS developer who owns CI/CD and App Store releases and explains the work to offshore developers. Staffing firms also recruit contract iOS engineers onto Bank of America (a Charlotte one-year contract, job BACJP00224429, posted August 31, 2026). Vendor marketing pages claim a slice of mobile work. None of that names the build system. Your notes don't either. The SRE role you tracked is platform work, so the Mac hosts belong to whoever runs mobile CI, whether that fleet is in the bank's account or a vendor's.

From the room, about 10:25 AM Pacific: the Nitro Mac boots from EBS, not from the internal drive, and the internal drive still has to be there for that boot to work. The public docs match the first half. An EC2 Mac boots only from an EBS-backed macOS AMI. The internal SSD shows up in Disk Utility and is not a startup disk. AWS does not manage or support it, and the stop/terminate scrub erases it. The AMI you keep is the EBS boot volume, same as a Linux image. Anything left only on the internal SSD is gone when Image Builder stops the instance at the end of the build. Apple Intelligence is unavailable because the Mac is booting from an external volume. [EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html), [Mac FAQ](https://aws.amazon.com/ec2/instance-types/mac/faqs/).

## Two quotas, and they are not the same thing

A pipeline is the saved definition. A build is one run of it. Image Builder counts them separately, per account, per Region. Both quotas are adjustable. Source: [EC2 Image Builder endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html).

| Quota | Default | What 100 means |
| --- | --- | --- |
| Image pipelines | 75 | One hundred pipeline objects is over the default. `CreateImagePipeline` fails with `ServiceQuotaExceededException` until the quota is raised. |
| Concurrent builds | 100 | One hundred builds in progress is the default ceiling for this account in this Region. The 101st hits the same quota error. Another account has its own 100. The same account in another Region has another 100. Linux, Windows, and macOS share the one count. |

So 100 pipelines running together is the concurrent-build cap for one account in one Region, and it is allowed on a default account. One hundred pipeline definitions is not, until you raise the pipeline quota. A pipeline with no schedule only runs when you call `StartImagePipelineExecution`. That call creates the image resource and queues that build. It does not raise the concurrent-build cap. [StartImagePipelineExecution](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_StartImagePipelineExecution.html).

Distribution is a third cap. One distribution configuration can copy an AMI to 50 target accounts at once, also adjustable.

## macOS spends the cap on Dedicated Hosts

The concurrent-build quota is shared by Linux, Windows, and macOS. A macOS build cannot use a normal instance. Each EC2 Mac instance is one bare-metal instance on its own Dedicated Host, and the host is the thing you pay for. The instance has no separate charge. Billing is per second, with a 24-hour minimum allocation, because of the Apple macOS license. You cannot release the host before those 24 hours. A one-hour build does not end the charge. Stopping the instance starts a scrub of the Mac's internal SSD. Metering pauses while the host is in `pending` for that scrub, up to 4.5 hours on Apple silicon, and you cannot launch again until the scrub finishes. When the host is available again, billing resumes until the 24 hours are up and you release it. A second build on that same allocation does not add a second 24-hour floor. Queue images of the same instance type on one host. Image Builder stops the instance to snapshot the AMI, so the next image waits out that scrub. A host only runs the instance type it was allocated for, so an M4 image and an Intel image are two hosts. [Mac FAQ](https://aws.amazon.com/ec2/instance-types/mac/faqs/), [Stop a Mac instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/mac-instance-stop.html).

From the room, about 10:27 AM Pacific: a fast scrub is about 20–30 minutes, so one host can finish about 1 to 1.5 images an hour, about 30 images if it keeps going all day. A need of about 30 images of one instance type stays on that one host, sequential. Past that, a queue manager picks concurrent hosts or keeps them sequential. The queue of images stays the same either way.

The 30 is the middle of that band. One image an hour is 24 in a day. One and a half is 36. A 20–30 minute scrub leaves the rest of the hour for the build itself: about 30–40 minutes at one per hour, about 10–20 minutes at 1.5. The public page gives ceilings, not this fast case. The instance sits in `stopping` for about 15 minutes, then the host is `pending` for the scrub: up to 50 minutes on x86, up to 3 hours on x86 when firmware updates, up to 4.5 hours on Apple silicon. Billing pauses while the host is `pending`. The next image cannot start until the host is `available` again. One firmware scrub eats several of those 30 slots, so the queue manager treats 20–30 minutes as the steady rate and the documented ceiling as a stall. [Stop a Mac instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/mac-instance-stop.html).

Image Builder has no sequential mode for a list of images. A pipeline runs when you call `StartImagePipelineExecution`, or on its schedule. The call returns as soon as Image Builder creates the image and queues that one build. A second start of the same pipeline while it is in use returns `ResourceInUseException`. Separate pipelines start together, up to the concurrent-build quota. The `instanceTypes` list is how a single build picks a machine: Image Builder chooses one listed type that has capacity. With a Dedicated Host set, it uses only a type that host supports. That pick happens when the build launches. It does not hold the next image until the Mac scrub finishes. The one wait Image Builder does document is `capacityWaitTimeoutSeconds` on an Auto Scaling group, from 0 to 3600 seconds, and that waits for an instance already in the group. A host stuck in `pending` is outside that wait. The queue manager gets sequential by calling `GetImage` until the image is terminal, waiting until the host is `available`, then starting the next pipeline. [StartImagePipelineExecution](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_StartImagePipelineExecution.html), [Infrastructure configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/create-infra-config.html).

## A thousand nightly images

From the room, about 10:56 AM Pacific: 100 workloads, about 10 images each, and they mostly want a nightly build. That is 1,000 image builds if every one runs every night. The concurrent-build quota allows 100 of them at once in this account in this Region, so the night is 10 waves. A 45-minute build is about 7.5 hours. A 90-minute build is about 15 hours. The queue manager keeps the in-progress count at or under 100, and lower if this account is also building other images.

Two stored-object quotas bind before the night starts. Image recipes default to 1,000 per account per Region, so 1,000 recipes sits on that ceiling. Image pipelines default to 75, so 1,000 pipelines, or even one pipeline per workload, needs a quota raise. A pipeline holds one recipe. `CreateImage` starts a build from a recipe with no pipeline object, and that build still takes a concurrent slot. [Quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html), [CreateImage](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_CreateImage.html).

The default schedule condition is `EXPRESSION_MATCH_AND_DEPENDENCY_UPDATES_AVAILABLE`. With a semantic version filter on the base image or components, the pipeline builds only when a matching version is new. An SSM parameter change for the base image counts too. `EXPRESSION_MATCH_ONLY` builds on every cron match. A quiet night can stay well under 100. A copy of one AMI to other accounts is distribution, up to 50 target accounts per configuration, and it is not another build. [Schedule](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/API_Schedule.html).

If 10 waves do not fit the night, the same 1,000 images can be split across Regions or accounts. Each account-Region pair has its own 100. On Mac, 10 images of one instance type fit on one host in a night at the fast rate of about 1 to 1.5 an hour. One hundred Mac workloads that all must finish the same night is 100 hosts, the whole concurrent quota, and 100 times the 24-hour host bill. The Mac slot limit is how many of those hosts you will pay for. Linux waves use the slots that remain.

## Build in the workload account

From the room, about 11:25 AM Pacific: give up the centralized build. A Terraform deploy puts each pipeline in the workload account. The guardrails that live in the platform account do not follow it, so the role that deploys that infra has to exist in the workload account. Ten images in one account is one wave of that account's own concurrent-build quota of 100.

The vCPU quota is also per account per Region. On-Demand usage is counted in vCPUs for a family, not as a cap on one instance type. The documented default for Standard (A, C, D, H, I, M, R, T, Z) is 5 vCPUs, and a new account can be lower. A build instance in the workload account draws from the same quota as the instances that workload already runs. [On-Demand quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html).

The AZ failure is a different error. `InsufficientInstanceCapacity` means that Availability Zone has no free On-Demand capacity for the instance type. It is not the account quota. Another account requesting that same type in that same AZ gets the same error. `VcpuLimitExceeded` is the account quota. Image Builder still avoids the AZ error by listing more than one instance type, and by launching in a subnet whose AZ has capacity. A single subnet pins the AZ. [Troubleshoot launch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/troubleshooting-launch.html).

## Spread the build subnets

From the room, about 11:29 AM Pacific: how many Availability Zones are there, and how does the Terraform put workloads in different ones. A Region has at least three. N. Virginia has six (`use1-az1` through `use1-az6`). Ohio has three. Oregon has four. N. California has three, and newer accounts see two. The count is the Region's, and an account can see fewer when a zone is constrained. [Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html), [Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html).

The letter name is not the physical zone. For accounts created before November 2025, `us-east-1a` in one account can be a different building from `us-east-1a` in another. Accounts created from November 2025 share that mapping, so every new account's `us-east-1a` is the same place. The AZ ID (`use1-az1`) is the same place in every account. Assign the build by AZ ID.

Image Builder takes one `subnetId`. That subnet is one AZ, and the `instanceTypes` list only changes the type inside it. A pipeline does not try the next subnet when the AZ is short. The module creates a build subnet in each AZ the account can use, hashes the account ID onto the AZ ID list, and points the infrastructure configuration at that subnet. A failed build retries with the next subnet on the list.

```hcl
data "aws_availability_zones" "region" {
  state = "available"
  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

data "aws_caller_identity" "current" {}

locals {
  az_count    = length(data.aws_availability_zones.region.zone_ids)
  az_index    = parseint(substr(md5(data.aws_caller_identity.current.account_id), 0, 8), 16) % local.az_count
  build_az    = data.aws_availability_zones.region.names[local.az_index]
  build_az_id = data.aws_availability_zones.region.zone_ids[local.az_index]
}

resource "aws_subnet" "build" {
  for_each          = toset(data.aws_availability_zones.region.names)
  vpc_id            = aws_vpc.build.id
  availability_zone = each.value
  cidr_block        = cidrsubnet(aws_vpc.build.cidr_block, 4, index(data.aws_availability_zones.region.names, each.value))
}

resource "aws_imagebuilder_infrastructure_configuration" "build" {
  name                  = "workload-build"
  instance_profile_name = aws_iam_instance_profile.builder.name
  instance_types        = ["m7i.large", "m6i.large", "m7a.large"]
  subnet_id             = aws_subnet.build[local.build_az].id
  security_group_ids    = [aws_security_group.build.id]
}
```

In N. Virginia that hash puts about one sixth of the workload accounts in each physical zone. The build subnet has no NAT gateway. Its route table needs the endpoint path below. Local Zones are filtered out by `zone-type`.

From the room, about 11:38 AM Pacific: ten workloads in `use2`, assumed to be four zones, and whether each apply takes a subnet in every zone and round-robins them. Ohio (`us-east-2`, AZ IDs `use2-az1` through `use2-az3`) has three zones. Oregon (`us-west-2`, `usw2-az1` through `usw2-az4`) has four. Each apply runs inside one workload account. The `for_each` creates a build subnet in every zone that account can see, and the infrastructure configuration uses one of them. Those extra subnets are for a retry. The apply does not launch a build in every zone. A subnet has no charge. A NAT gateway per zone, per account, does.

The hash is not a round-robin. Each account computes its own index, so ten accounts can clump, several on `use2-az1` and none on `use2-az3`. Even spread is a list the deployer owns. Sort the ten account IDs and pass `index % 3` into that account. Ten accounts across Ohio's three zones land 4, 3, and 3. That index holds only while the sorted list stays the same. A new account ID that sorts into the middle moves every account after it.

From the room, about 11:44 AM Pacific: if that move happens, does the pipeline care. The AMI does not. An AMI is regional. Images already built stay as they are, and an instance launched from one can start in any zone in the Region. Updating the infrastructure configuration points the next build at the new subnet. A build already running keeps the subnet it started with. The placement settings do not affect instances launched from the output image. [Manage infrastructure configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/manage-infra-config.html).

The next build fails only if the new subnet cannot run it. There is no NAT gateway on this path. The new subnet's route table needs the same endpoint routes as the old one. The subnet needs a free IP. A security group is VPC-wide, so the same group still applies. A test that is allowed only from the old subnet CIDR fails until that rule includes the new CIDR. An instance type missing from the new zone is the same capacity miss as before, and the `instanceTypes` list is what absorbs it. On Mac, the Dedicated Host stays in the old zone. A subnet in another zone cannot use that host, and a host in the new zone is a new 24-hour allocation. The old host keeps billing until you release it.

Store the assignment as `account ID -> AZ ID` the first time an account is added. Later accounts take the next zone. Existing accounts do not move, so the pipeline does not change zones unless you edit that map.

## No NAT, shared endpoints

From the room, about 11:48 AM Pacific: the build subnet may be the one that connects to the shared services account, so the instance can use the EC2 Image Builder endpoint. There is no NAT. The build instance has no public IP. It reaches AWS on port 443 through endpoints. Image metadata at `169.254.169.254` stays on the instance and needs no route.

The instance itself has to reach four interface endpoints, plus S3. Image Builder drives the build with Systems Manager, and the step that checks the SSM Agent times out when those endpoints are missing. The names are `com.amazonaws.<region>.imagebuilder`, `ssm`, `ssmmessages`, and `ec2messages`. S3 is separate. The instance downloads the TOE application, managed components, and the SSM Agent from S3, and an Amazon Linux build also reads its package mirror from S3. The S3 endpoint policy has to allow `s3:GetObject` on `ec2imagebuilder-toe-<region>-prod`, `ec2imagebuilder-managed-resources-<region>-prod`, and `amazon-ssm-<region>`. Logs to CloudWatch add a `logs` endpoint. [Image Builder VPC endpoints](https://docs.aws.amazon.com/imagebuilder/latest/userguide/vpc-interface-endpoints.html), [SSM Agent check](https://repost.aws/knowledge-center/image-builder-verification-ssm-agent).

Those interface endpoints can live in the shared services VPC. Each one is an ENI in a subnet there. The workload build subnet does not contain the ENI. Its route table sends the shared services CIDR to the transit gateway, and the shared VPC routes the workload CIDR back. A Route 53 private hosted zone for the service names is associated with the workload VPC, so `imagebuilder.<region>.amazonaws.com` resolves to the private ENI instead of a public address. The endpoint security group allows inbound 443 from the workload CIDR. An endpoint policy can limit that to the organization id.

S3 does not follow that path when the shared account only has a gateway endpoint. A gateway endpoint is a route in one VPC. Traffic that arrives over a transit gateway cannot use it. Each workload VPC keeps its own S3 gateway endpoint, and the build subnet's route table carries the S3 prefix list. That endpoint is free. An S3 interface endpoint in the shared VPC is the version that can be shared, and it is a paid ENI plus the private hosted zone for the S3 names.

A new Availability Zone does not need its own copy of the shared ENI. The build instance can reach an ENI in another zone over the transit gateway. The new subnet fails the build when its route table is missing either the shared services CIDR or the S3 prefix list. The symptom is the SSM Agent check timing out, or an Amazon Linux build timing out on the mirror list.

One hundred macOS builds at once means one hundred Mac Dedicated Hosts allocated in that Region, for at least 24 hours each, even when the AMI build itself finishes in a couple of hours. The default quota for every Mac host family is 0, and it is adjustable: `Running Dedicated mac1 Hosts`, `mac2`, `mac2-m2`, `mac2-m2pro`, `mac2-m1ultra`, `mac-m4`, `mac-m4pro`, `mac-m4max`, `mac-m3ultra`. [EC2 instance type quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html).

Image Builder will not allocate that host for you. The infrastructure configuration has to set tenancy to `host`, and the instance type has to be one the host supports. Auto-placement can pick an already allocated host. A host id pins the build to one machine. A second pipeline pointed at that same host still tries to launch, and the launch fails while the host is `pending`. [Infrastructure configuration](https://docs.aws.amazon.com/imagebuilder/latest/userguide/create-infra-config.html).

```json
{
  "name": "macos-infra-config-auto-placement",
  "instanceProfileName": "EC2InstanceProfileForImageBuilder",
  "instanceTypes": ["mac1.metal", "mac2.metal"],
  "placement": { "tenancy": "host" }
}
```

The Apple license allows up to two additional macOS copies in virtual machines on a Mac you already run. That is guest density on one host. It is not two Image Builder builds per host. Image Builder launches the EC2 Mac instance, and that instance is one per host.

## Mac versus AL2023

AL2023 is the fleet. A Mac host is a specialized build machine that happens to sit in the same account.

The infra properties that matter for an SRE platform all sit with AL2023: shared tenancy, per-second billing with no daily floor, Spot, Auto Scaling, the ordinary Image Builder concurrent-build quota, and every Region. A Mac host is one Dedicated Host, one instance, a quota that starts at 0, no Spot, and a 24-hour minimum allocation whether the build took an hour or a day. Savings Plans can take up to 44% off the host rate with a 3-year commitment. [Mac FAQ](https://aws.amazon.com/ec2/instance-types/mac/faqs/).

N. Virginia on-demand rates from the AWS price list:

| Machine | What you get | Rate | Floor for one allocation |
| --- | --- | --- | --- |
| `mac2` Dedicated Host | M1, 8 cores, 16 GB | $0.65 per host hour | $15.60 |
| `mac-m4` Dedicated Host | M4, 10 cores, 24 GB | $1.23 per host hour | $29.52 |
| `m7g.xlarge`, Linux, shared tenancy | 4 vCPU, 16 GiB | $0.1632 per hour | None. Stop it and the charge stops. |

A one-hour AMI build on the M1 host still costs $15.60. The same hour on that Graviton instance costs $0.16. A host left up for a 730-hour month is about $475 for the M1 and about $898 for the M4, against about $119 for the Graviton instance. EBS is extra on both. These are not the same computer. The price gap is the cost of Apple hardware plus the license floor.

The business case is the workload AL2023 cannot run. Xcode, `codesign`, notarization, the iOS Simulator, and an App Store build require Apple hardware and macOS. Apple's license is why the host exists. Graviton arm64 does not run the Apple toolchain. The Mac's advantage inside AWS, compared with a Mac mini in an office or a third-party Mac CI, is that the build stays in the VPC with the same IAM, EBS, CloudTrail, Systems Manager, and Image Builder as the rest of the estate. That matters when the company ships an Apple app or the build is not allowed to leave the account.

## Workloads that have to be macOS

These are the jobs that need Apple hardware and macOS. Everything else in a normal SRE estate runs on AL2023.

| Workload | Why it has to be a Mac |
| --- | --- |
| Compile an iOS, iPadOS, watchOS, tvOS, visionOS, or Mac app | Xcode and the Apple SDKs run on macOS. [Xcode](https://developer.apple.com/xcode/) |
| Sign that app, notarize it, and staple the ticket | `codesign`, `notarytool`, and `stapler` ship with Xcode. Gatekeeper and the App Store check that ticket. [Notarizing macOS software](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) |
| Run the iOS Simulator, or an XCTest that needs it | The simulator is part of Xcode on the Mac. |
| Build or test the Mac itself | A golden macOS image, TCC prompts, SIP, MDM enrollment, a remote-desktop agent, or any vendor agent that is a macOS binary. This is the CMP403 agenda. |
| A CI job whose product is one of the rows above | React Native, Flutter, and Electron can be edited anywhere. The step that produces the signed iOS or Mac binary is the Mac step. |

A command-line tool compiled for `darwin/arm64` from Linux, with no Apple frameworks and no Gatekeeper signature, does not need a Mac. The moment it links an Apple SDK or has to pass notarization, it does.

Android builds, containers, services, Linux AMIs, web apps, and Kubernetes nodes do not need a Mac.

Keep the service platform, the Linux golden image, the agent host, and the Kubernetes nodes on AL2023.

## When this is worth it

Image Builder for macOS adds no fee on top of the host. It is available in the Regions where the Mac instance type exists. Request the host quota for the family you will launch, keep that host for the day, and run the AMI builds on it one after another. One hundred parallel Mac pipelines is one hundred host-days. [macOS in Image Builder](https://aws.amazon.com/blogs/aws/ec2-image-builder-now-supports-building-and-testing-macos-images/).

## The other friction the abstract names

TCC is Transparency, Consent, and Control. It is the macOS prompt that asks a person before an app may use the camera, microphone, screen recording, accessibility, full disk, contacts, or similar. The record of those answers lives in a TCC database. On a laptop someone clicks Allow. On an EC2 Mac image build nobody is there, so the dialog stops the pipeline.

Writing that database directly, with no person at the screen, requires System Integrity Protection to be off. EC2 Mac exposes SIP configuration through the API. An MDM privacy profile can pre-approve many of the same permissions, which is why the session pairs TCC with MDM enrollment. Systems Manager and a remote desktop agent such as DCV belong in the AMI, because a fresh macOS AMI has neither. [DCV on EC2 Mac](https://aws.amazon.com/blogs/desktop-and-application-streaming/enabling-remote-macos-development-with-amazon-ec2-mac-and-amazon-dcv/).

A published fleet that does this at scale is Cognition's Devin macOS hosts: one Dedicated Host per Mac, 24-hour minimum, and two guest VMs per host under the Apple license, across six Regions. That is session density on a standing fleet, not 100 Image Builder pipelines. [Cognition on EC2 Mac](https://aws.amazon.com/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/).

## Read next

1. [Image Builder quotas](https://docs.aws.amazon.com/general/latest/gr/imagebuilder.html)
2. [Infrastructure configuration, macOS placement](https://docs.aws.amazon.com/imagebuilder/latest/userguide/create-infra-config.html)
3. [EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html) and the [Dedicated Host quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html)
4. [Image Builder macOS announcement](https://aws.amazon.com/blogs/aws/ec2-image-builder-now-supports-building-and-testing-macos-images/)
5. [Cognition's EC2 Mac fleet](https://aws.amazon.com/blogs/architecture/ai-coding-agents-on-amazon-ec2-mac-how-cognition-scales-devin-for-macos/)
