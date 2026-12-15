+++
date = '2026-12-05T21:05:00+05:45'
draft = false
title = 'Why care about docker?'
+++
Before I try to understand any technology, I always start with why should I care? What happens if I don't care about it? What do I lose? I am stubborn to learn anything if I don't get a proper reason why I am learning it. "Because companies ask for it" is a boring answer. It's the same answer I used to get in school: "Because it's asked in an examination". If the response is such, then the whole point of learning is not coming from curiosity, it's coming from what is already established, and in demand. I think learning what is in demand is good, but for me, it does not satisfy my curiosity. "Because most companies use it?" That's fine reasoning, so now the next question is: why do all companies use it? What happens if today we remove all containers from this world? If I am doing a tech startup, and my engineers or I don't know about containers, what would I miss? Software can still run, no? So why do I care?

That's how I reasoned, and came to learn about the technology. Thanks to AI, I can keep asking questions further and further… which leaves me with more questions than answers, but it does satisfy my curiosity. So, through that lens, I will give my understanding of Docker in my own words and my mental framework of why we should care.

## Our business without Docker

We are developing software, we test it, it runs fine on our machine, we put it on the server, it crashes. Turns out, our development environment had different dependency versions and runtime from the server. Now what? Try to make it the same. After much time, we made it run on the server too. Business is doing well, demand increases, one machine can't handle all the requests unless we keep making the same machine powerful by adding more RAM and replacing the CPU with a more powerful one, which turns out to be much more expensive. We found out, adding another computer would be cheaper. Now, again with the same hassle, we go and configure the new computer to run our application.

Now, our business also needs other software. It seems like this software needs to be developed in a different programming language. We developed it on our machine, gave it to our other engineer to test it, and it crashed on his machine. After some hassle, we made it work on his laptop. After a few days he saw that the other project he was working on did not run. It turns out he made his machine's environment work for the new software our business had given him for testing, but broke it for the other project he was working on.

How many projects might we be working on on our machine? Probably many. How much would they differ in the dependencies from each other? Rarely do two projects have the same dependencies. Should the majority of our precious engineering time be spent on solving real world problems, or keep configuring each other developer's machine, the testing machine and the server?

What just happened here? Environment inconsistency. If different dependency versions didn't break our software, and different runtime versions didn't matter, we would not have problems with environment inconsistency. So, what do we do? Do business with Docker.

## Our business with Docker

Everybody's machine from engineers to servers runs Docker. We no longer mess up our machine environment. We just developed a new application, and we gave it for testing to another engineer. She, without even thinking about what the environment is, is running the software and testing it. Our server configuration time also went down by a lot. When new computers are added for more requests, engineers don't even have to think about what environment it will have. They designed the environment once, and shared it along with applications everywhere. Configure once, run anywhere… Our precious engineering time is mostly spent on solving real world problems, and we put our competitor who didn't use Docker in the dust.

## What is Docker then?

If we look at the standard definition, Docker is an open-source software platform used to build, share, and run applications inside isolated, lightweight packages called containers. Too much jargon. What is a container? Why is it a lightweight package? What does it even mean? Was it heavy at some point? Running an application inside isolation sounds tempting… will it fix my business without Docker?

Let's start with containers. It is basically a software environment, which you run on your computer to isolate your application running inside it to be treated as a separate process from your host.

### Why isolate

Why should we isolate? What was the problem earlier? It crashed due to different dependencies. If we isolate one software with its own dependencies, and when we need another software, it would have its own dependencies and be isolated from the other… it will fix the crashing issue. Wait, is Docker the only one that provides isolation?

### Ways of isolation

Isolation can be provided by virtualization too. Virtualization runs a separate operating system on top of our machine, so why use containers? Because running a separate operating system for each application is resource heavy. It means, with a given computation resource, we end up running fewer applications with virtualization compared to if we use containers. Virtualization does provide stronger isolation than containers, but it seems like the isolation provided by containers was enough to solve environment inconsistency.

### Sharing containers

We may isolate the processes we run, but what if we can't share the container easily? We would again have to spend time configuring each machine. Container images solve the issue. We develop the image of our application. What is there in the image? It consists of all the dependencies, and the runtime of our application. This means, you build a container image of your application, share the image, and run the containers. We do need to spend time building a container image, but we spend it once, instead of configuring every machine.

## Fine, I care now. Mostly.

Back to where we started: if we removed all containers from this world, what would we miss? Software can still run, no? It can. Nothing breaks on day one. What we would miss is time. Every new server, every new engineer, every new project would mean configuring an environment again, and our engineers would spend their days on that instead of solving real world problems. Virtualization could save us too, but we would pay for a separate operating system per application. Containers gave us isolation that was enough, and images let us configure once and run anywhere. If I am working on a small project that only ever runs on my own machine, I might miss very little. But for a business, I think this is what we would miss.

Now I have a new question though. If containers and virtual machines both isolate our application, how can a container be so much lighter? Was a virtual machine carrying something extra all along? That is what I want to find out next.

