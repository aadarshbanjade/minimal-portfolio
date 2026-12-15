+++
date = '2026-12-09T14:54:13+05:45'
draft = true
title = 'What Makes Docker Tick'
+++

We know, docker makes isolated environment to run our programs in a container, and sharing that environment means, sharing the image. Knowing what it does is one thing, and actually doing is different thing. So, let's get familiar with docker containers and image.

## Pulling images and Running containers
Many times, we are interested in running containers than building an image. First, let;s pull some images that is already in internet, and we will run containers out of it.

### Pulling images
Now, where to get images from? Docker hub is the marketplace for the images. You can find alot of the images from operating system, databases, software and various other tools. Heck, u can have image of docker itself. How do we pull images out of docker hub? When we run docker pull command, by default it assumes u want to pull images from docker hub. Let's pull hello-docker image.

```bash
docker pull hello-world
```

We got the image. How we know what image we have pulled? We run:
```bash
docker images
```
or 
```bash
docker image list
```

Every image we have built, or pulled from anywhere, will show here. We got the image, now let's run container out of it.

### Running containers

To run containers out of any image, we have to run `docker run` command. This will tell the docker that, we want to run a container. But from which image? We need to specify.
```bash
docker run hello-world
```

If setup is all working, we should get the output as hello-world. Why did it terminated? Why it didn't keep running? Our application need to keep running no? In simple words, if there are application that needs to be kept running, it will keep running. The nature of the program, and what arguments we pass to the container will determine if a conatiner will terminate after run or not. So, when we run container out of any image, either it will keep running, or it will terminate. In `hello-world` image, it terminated printing the output.

How to know what containers are running, or stopped? Thankfully, docker gives us simple command to see all the containers that we have run.

```bash
docker ps -a
```






## Images of docker
We know the purpose of docker image, share it. But, what does it consist of? We write ahead what the application dependencies are, install them, and before we install them we select which operating system environment to install on. Then when we build one image, that image can be shared and run many containers out of it.  U first build image where u define your environment: may be u want it to be ubuntu, or more minimal like alpine, and on top of that u copy your code in to it, and install dependencies and all. Then u store that as image. Now that image u share and is runned as container anywhere u like. This image thing allowed portability. Now, the image u had of hypervisor is extremely huge compared to that of container. So, sharing images of hypervisor will take more bandwidth, time, and heavy compared to very small image size of containers. So hence, they got sold in idea of portability of container.
