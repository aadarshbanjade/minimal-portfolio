+++
date = '2026-12-25T16:00:00+05:45'
draft = false
title = 'Getting my homelab online'
+++

The first thing I had to figure out was why the internet wasn't working on my Proxmox server.

The problem was that I hadn't configured the default gateway. Interestingly, the kernel's IPv6 routing table was populated dynamically, but that hadn't happened for IPv4. So IPv4 traffic wasn't getting where it needed to go.

I initially tried `192.168.1.1` as the gateway, but that was wrong. My actual gateway was `192.168.1.254`.

![Proxmox network configuration](/images/homelab/image40.png)

![Gateway error before correction](/images/homelab/image65.png)

With that fixed, I could finally move on to hosting something.

## First application: Linkding

I decided to start with Linkding, a self-hosted bookmark manager.

I pulled the Docker Compose file from GitHub, but initially, I was getting an HTML response instead of the actual YAML file. After some investigation, I found that I could append `?raw=true` to the URL to retrieve the raw file.

Another mistake I made was confusing `-o` and `-O` in `wget`. The lowercase option writes the output to a file, while the uppercase option specifies the output document.

The commands that worked were:

```bash
wget 'https://github.com/sissbruecker/linkding/blob/master/docker-compose.yml?raw=true' -O docker-compose.yml

wget 'https://github.com/sissbruecker/linkding/blob/master/.env.sample?raw=true' -O .env
```

In the `.env` file, I changed the bind-mount location on my host machine to `./app_data/linkding`. Everything else stayed at its default.

![Linkding .env bind-mount configuration](/images/homelab/image58.png)

And there we go. Linkding was up and running.

![Linkding running with Docker Compose](/images/homelab/image54.png)

I'll keep using it and see what issues I run into later. So far, it's working fine.

## Making it accessible outside my home network

Now I wanted to access Linkding even when I wasn't connected to my home network.

I had two options with Tailscale:

1. Install Tailscale on the Proxmox server and configure subnet routing.
2. Install Tailscale on every VM and configure access to each one individually.

I preferred the first option. It seemed like less maintenance, and I couldn't find a strong reason to install Tailscale on every VM unless subnet routing turned out to be difficult to maintain.

The idea was to let Proxmox act as the gateway to my home network. The applications would run inside containers, the containers inside VMs, and Proxmox would provide access to the network.

The Tailscale documentation made the initial setup fairly straightforward.

First, I enabled IP forwarding on Proxmox.

![Enabling IP forwarding on Proxmox](/images/homelab/image10.png)

Then I advertised my home network's subnet:

```bash
tailscale set --advertise-routes=192.168.1.0/24
```

This allowed me to access devices on my home network through Tailscale.

![Tailscale subnet route configuration](/images/homelab/image42.png)

## The DNS problem

I also wanted to install Linkding as a Progressive Web App on my phone. But there was a problem: the browser wouldn't let me install it without HTTPS.

So I enabled HTTPS in the Tailscale console and generated the required certificate on Proxmox using `tailscale cert`.

![Tailscale HTTPS certificate command](/images/homelab/image17.png)

Except DNS wasn't working.

Direct IP communication worked, but when I tried to ping `google.com`, it failed. I checked `/etc/resolv.conf` and found that Tailscale was managing the DNS configuration.

![Ping failing on DNS resolution](/images/homelab/image22.png)

I then checked the DNS status using:

```bash
tailscale dns status
```

![Tailscale DNS status output](/images/homelab/image34.png)

The upstream DNS server was `100.127.255.165`. That appeared to be the DNS server provided by WorldLink, my ISP.

I checked DNS from my Mac, and it worked there. So I needed to isolate the problem.

![DNS working from Mac](/images/homelab/image35.png)

I brought Tailscale down on Proxmox and tried `nslookup` again.

It worked.

![nslookup working with Tailscale down](/images/homelab/image76.png)

That told me Tailscale was involved. But why?

After some research, I found that Tailscale installs an iptables rule to block traffic from the `100.64.0.0/10` range when it arrives through an interface other than `tailscale0`. This helps prevent IP spoofing.

![Checking firewall service status on Proxmox](/images/homelab/image3.png)

![Checking pve-firewall service](/images/homelab/image38.png)

![iptables rules showing Tailscale ts-input rule](/images/homelab/image64.png)

The problem was that WorldLink's DNS address also fell inside that range.

I had three reasonable options:

1. Use a DNS server outside that range, such as Google DNS (`8.8.8.8`) or Cloudflare (`1.1.1.1`).
2. Remove the Tailscale firewall rule.
3. Create an exception for WorldLink's DNS server.

The first option seemed the easiest and most sensible. I didn't see a strong reason to prefer WorldLink's DNS over Google or Cloudflare. Removing the firewall rule didn't seem like a good idea either. It exists for a reason, and I preferred not to disable a security measure just to get DNS working.

Changing `/etc/resolv.conf` wouldn't solve the problem because Tailscale was managing it. Instead, I configured the upstream DNS server through the Tailscale console and enabled DNS override.

![Configuring upstream DNS override in Tailscale console](/images/homelab/image71.png)

I checked the status again, ran `nslookup`, and finally, DNS was working.

![Updated Tailscale DNS status](/images/homelab/image73.png)

![Successful nslookup](/images/homelab/image44.png)

Now I could generate the certificates successfully.

![Successful tailscale cert generation](/images/homelab/image29.png)

## Linkding, accessible from anywhere

After setting up the HTTPS access and configuring the application port, I could access Linkding through Tailscale.

![Configuring port 9090 for Linkding](/images/homelab/image39.png)

![Linkding accessible over Tailscale](/images/homelab/image4.png)

I also opened it on my phone using Chrome and installed the PWA.

That was the first application running in my homelab, accessible from outside my home network.

Not a bad start.

---

*Next in the homelab series: [Moving beyond Linkding: Self-hosting Immich](/posts/moving-beyond-linkding-self-hosting-immich/).*
