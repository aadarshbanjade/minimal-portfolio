+++
date = '2026-12-25T16:01:00+05:45'
draft = false
title = 'Moving beyond Linkding: Self-hosting Immich'
+++

*Previously in the homelab series: [Getting my homelab online](/posts/homelab/).*

Now that Linkding was running, I wanted to host another application.

Immich was the one I was most excited about.

The problem wasn't limited to me. My whole family was running into the same issue: Google Photos storage kept filling up, and once it was full, we couldn't even receive emails. Paying a subscription to store memories that we want to keep for decades didn't make much sense to me.

I thought Immich could be the most impactful application in my homelab, especially for my family.

## Getting Immich running

I went through the official documentation and started setting it up using Docker Compose.

I changed three environment variables from their defaults. One was the PostgreSQL database password. The other two were the locations for the database files and uploaded assets.

At the time, I thought I would eventually separate the application data from the VM. That would make backups easier, and I wouldn't have to worry about taking snapshots of the entire VM. I could create a new VM and deploy the application again because the containers running the application were stateless.

At least, that was my initial thinking.

I ran Docker Compose, but Immich didn't start because there wasn't enough storage.

![Immich Docker Compose startup](/images/homelab/image66.png)

![Out of storage error](/images/homelab/image20.png)

I checked the VM configuration and found that I had allocated only 3.9 GB.

![VM disk space check showing 3.9 GB](/images/homelab/image50.png)

I knew exactly why. Initially, I was only thinking about Linkding. I hadn't planned what else I might host, so I had allocated a small amount of storage.

My original thinking was simple: one VM per application. If a VM was only running Linkding, it wouldn't need much storage because bookmarks are lightweight.

But after thinking about it, one VM per application seemed like unnecessary overhead. I'd have to maintain separate operating systems, and what would I gain? Isolation, which containers already provide to some extent.

I started considering a different architecture: one VM for web applications, another for storage and NAS-related workloads, and a third disposable VM for experiments.

For now, I increased the existing VM's storage by 20 GB.

![Adding 20 GB to VM disk in Proxmox](/images/homelab/image45.png)

![Checking new disk size inside VM](/images/homelab/image12.png)

I resized the root partition inside the VM and tried starting the containers again.

![Resizing root partition](/images/homelab/image61.png)

![Extending filesystem](/images/homelab/image8.png)

![Verifying resized disk space](/images/homelab/image57.png)

This time, everything started without errors.

![Immich containers running without errors](/images/homelab/image27.png)

Immich was running on port `2283`. I opened the web interface, created an account, and started exploring.

![Checking Immich listening port 2283](/images/homelab/image51.png)

![Immich web interface](/images/homelab/image24.png)

![Creating Immich admin account](/images/homelab/image14.png)

![Immich onboarding and 3-2-1 backup reminder](/images/homelab/image72.png)

## I was already liking it

Immich was more intuitive than I expected. I was already liking it more than Google Photos, haha.

I configured Tailscale so I could access it outside my home network, installed the mobile application, and tested it.

![Tailscale serve configuration for Immich](/images/homelab/image6.png)

![Accessing Immich over Tailscale](/images/homelab/image33.png)

Everything worked. I could access Immich from my phone, and uploading photos worked too.

![Immich mobile upload test](/images/homelab/image21.png)

![Immich mobile app working](/images/homelab/image78.png)

I also explored the administration page. Unlike Linkding, I didn't have to go to the CLI to create users. That was useful, especially because I wanted to share this with my family.

I tried uploading some photos from my phone and checked where Immich stored them. They were in the library directory, as expected.

![Immich administration page](/images/homelab/image52.png)

## I started thinking about data durability

At this point, I was no longer treating Immich as just another application to experiment with.

I was going to put my family's memories in it. I couldn't simply treat it as an experimental testing ground. I needed to make sure their data wouldn't get lost.

My next idea was to create a NAS and separate stateless and stateful workloads. I thought about putting the database and web server processes in separate VMs.

But after thinking and researching further, I couldn't find a convincing reason to do that right now.

Why did I need separate VMs?

My actual goal wasn't to have a more sophisticated architecture. My goal was to make sure our data wouldn't be lost.

Putting database processes in a separate VM wouldn't solve that problem. If the storage containing the data failed, separating the database process wouldn't magically protect the data.

I also had limited compute resources. If I kept creating new VMs for possibilities that might become useful later, I wouldn't be doing justice to the hardware I currently had.

When I upgrade my homelab, I can reconsider separating the database and web server processes.

For now, I decided to use the external hard drive as a backup destination. The primary data would remain on the SSD, and the backup would go to the HDD.

I didn't need a NAS yet either. Only one machine was accessing the HDD. When the need arises, I can turn it into a NAS.

For now, backup setup.

This was a change in how I was approaching the problem. I had started by thinking about VM separation and architecture. Eventually, I realized that what I actually needed was a reliable backup mechanism.

---

*Next in the homelab series: [Can I actually recover my data?](/posts/can-i-actually-recover-my-data/).*
