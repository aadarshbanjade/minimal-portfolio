+++
date = '2026-12-30T09:17:42+05:45'
draft = false
title = 'How to use Docker'
+++

We know Docker makes an isolated environment to run our programs in a container, and sharing that environment means sharing the image. Knowing what it does is one thing, but actually using it is different. So, let's get familiar with Docker containers and images.

## Pulling images and running containers

Many times, we are more interested in running containers than building images. First, let's pull some images that are already available on the internet and run containers from them.

### Pulling images

Now, where do we get images from? Docker Hub is the marketplace for Docker images. You can find all sorts of images there, from operating systems and databases to software and various other tools. Heck, you can even find an image of Docker itself.

How do we pull images from Docker Hub? When we run the `docker pull` command, Docker assumes we want to pull images from Docker Hub by default.

Let's pull the `hello-world` image.

```bash
docker pull hello-world
```

![Pulling the hello-world image](/images/use-docker/docker-pull-hello-world.png)

We got the image. How do we know what images we have pulled? We run:

```bash
docker images
```

or

```bash
docker image list
```

![Listing pulled Docker images](/images/use-docker/docker-images.png)

Every image we have built or pulled from anywhere will show up here. We got the image, so now let's run a container from it.

### Running containers

To run a container from any image, we use the `docker run` command. This tells Docker that we want to run a container. But from which image? We need to specify that.

```bash
docker run hello-world
```

![Running the hello-world container](/images/use-docker/docker-run-hello-world.png)

If everything is set up correctly, we should get the output from `hello-world`.

Why did it terminate? Why didn't it keep running? Our application needs to keep running, no?

In simple words, if an application is designed to keep running, it will keep running. The nature of the program and the arguments we pass to the container determine whether a container will terminate after running or stay alive.

So, when we run a container from an image, it can either keep running or terminate. In the case of the `hello-world` image, it printed the output and exited.

How do we know what containers are running or have already run? Docker gives us a simple command to see all the containers we have created:

```bash
docker ps -a
```

![Listing all containers with docker ps -a](/images/use-docker/docker-ps-a.jpg)

`docker ps` shows only currently running containers, while `docker ps -a` shows all containers regardless of their state (running, stopped, exited, or created).

This command doesn't care whether the containers are running or stopped. It displays all of them.

What do we do with stopped containers? We can start a container again with the following command:

```bash
docker start <container-id>
```

or

```bash
docker start <container-name>
```

"I can run the container again from the image with `docker run <image-name>`. Why should I use the command above?"

First, you will lose the existing container's state. If there was something already inside the container that came after a certain process, request, or whatever, you won't get that same state with the `docker run <image-name>` command.

Why? Because when we run that command, we create a new container from the image. If we do that, we can see another container using the same image when we run `docker ps -a`.

But if we are going to spin up a new container from the image, it's good to remove the old one if we no longer need it. Otherwise, the list will keep growing with stopped containers.

To do so, we can use either the container name or the container ID:

```bash
docker rm <container-name>
```

or

```bash
docker rm <container-id>
```

What about stopping already running containers? Yes, you guessed it right—here too, you can use either the container name or the container ID:

```bash
docker stop <container-name>
```

or

```bash
docker stop <container-id>
```

Stopping and removing are two different things. `docker stop` stops a running container, while `docker rm` removes a stopped container.

### Common options to start containers with

If you notice the above, the container name was automatically given by Docker. They are cool names, but sometimes we want to name our containers ourselves. We do so by passing the `--name` option.

```bash
docker run --name <container-name> <image>
```

Here are some common options that I frequently start containers with:

| Option | Purpose |
|---|---|
| `--name` | Name the container |
| `-d` | Run the container in detached mode |
| `-p` | Map a port on the host machine to a port inside the container |
| `-e` | Pass environment variables to the container |
| `--env-file` | Pass environment variables from a file, such as `.env` |
| `-v` | Create a volume mount or bind mount for persistent storage |

I don't go around memorizing all the options Docker has. I never did. But I know these options by heart because I discovered them as I needed them.

At least, we should first reason about why an option exists. Ask questions like, "What would we lose if Docker didn't have this option?" for example.

Let's look at an example of running a MySQL database by pulling an image and running it as a container. I used to run this container during my database class in college.

```bash
docker run --name mysql_for_class -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=12345 mysql:latest
```

![Running MySQL container with docker run](/images/use-docker/image30.png)

There are lots of things going on here. Bear with me.

We know `docker run` means we are telling Docker to run a container. Nothing else.

Then we provide a name, which is obvious. Now, `-d` means detached mode. Why would I need that?

Without it, Docker attaches the container's output to our terminal. It will keep showing the logs, and the terminal stays attached to the container.

Look at what happens without detached mode.

![Container running in attached mode](/images/use-docker/image3.png)

It captured my input in the terminal. "Why not just press Ctrl+C?" I thought it would kill the terminal, but I saw that it was actually sending a signal to the container. Depending on the application, this can stop the container.

So, I think we can work with the attached mode too. But `-d` is convenient, c'mon.

`-d` exists so the container can run in the background without keeping our terminal attached to its output.

Next, `-p` means port mapping. It's simple: we want to map the port inside the container where the application is running to a port on our host machine.

The syntax is simple. First, we provide the host machine port we want to open, and then the port inside the container.

I don't know why, but I made a lot of mistakes assuming the first one was the container port and the second was the host port. Many times.

Next option is `-e`. If you saw it in the table above, it means we are passing an environment variable.

The variable here is `MYSQL_ROOT_PASSWORD`, and we set its value to `12345`.

"Why do I need to specify an environment variable?"

It depends on the software we are running. Many of the software we develop and use require environment variables.

![MySQL complaining without required environment variable](/images/use-docker/image16.png)

Some databases, like MongoDB, can run without us providing any environment variables, but MySQL complains if we don't provide the required ones.

Let's run MongoDB without the `-e` option.

![Running MongoDB without environment variables](/images/use-docker/image22.png)

It does not complain. So, it depends on the software we are using. Sometimes `-e` is mandatory, and sometimes it's optional.

Finally, the last thing we have provided is the image name. `mysql:latest` is the image we are giving Docker.

It may look confusing at first, but remember that when giving an image name in the `docker run` command, we don't need to provide any option for it.

What I mean by that is, when I want to give an environment variable to the container, I need to use the `-e` option. When I need to make data persistent, either through a bind mount or volume mount, I need to provide the `-v` option. Similarly, for the container name, I use `--name`, and so on.

But when we have to give an image, we don't need to specify anything.

Of course, we need to remember that the first thing is always `docker run`. After that, we can provide options.

There is a pattern to how we write a `docker run` command:

1. First, start with `docker run`. No question about that.
2. Second, provide the options we want to pass to the container. The order of options does not matter. Meaning, whether I put `-e` first or `--name` first, it doesn't matter.
3. Third, the image name comes after we have written all the options.
4. Fourth, whatever we write after the image name goes straight to the container as arguments. Docker won't care whether we are writing actual Docker options or random commands. It will pass them to the container, and whatever answer we get comes from the container environment, not from Docker itself.

These four rules are not something you need to memorize. I got this mental picture by making lots of mistakes, and I just wrote them down for clarity. Use it if it's helpful. Otherwise, ignore it if it sounds more confusing.

Practice, break things, and things will click. That's how I learn.

But there can be lots of options, no? Like, lots of options. And who knows how many containers we may need to run?

After running a few containers, it already starts to feel repetitive. So, to solve that, we have Docker Compose.

Instead of writing `docker run` and providing all those options, we declare them in a file.

![Docker Compose file for MySQL](/images/use-docker/image9.png)

For our MySQL container above, the Docker Compose file will look something like this:

![Running MySQL with Docker Compose](/images/use-docker/image20.png)

## Multiple containers with one Docker Compose file

One `docker run` command means one container. If we need another container, we need to run another `docker run` command.

But one Docker Compose file can spawn multiple containers.

Let's add a MongoDB database to start alongside our MySQL container. We can edit the Docker Compose file and add something like this:

![Docker Compose file with MySQL and MongoDB](/images/use-docker/image24.png)

![Starting multiple containers with Docker Compose](/images/use-docker/image15.png)

Look, both containers started. Let's see with `docker ps`:

![Checking running containers with docker ps](/images/use-docker/image8.png)

That's how we write a Docker Compose file. It's just the beginning. We can make it do more crazy stuff too.

I think getting used to Docker Compose files may take a little time because the syntax can be confusing. Some things require `:`, some require `-`, but with enough practice, we can see the pattern and it becomes second nature.

## Images in Docker

Why do we need images? To share the environment in which our application runs.

When containers are running, we don't share those running containers. We share the images used to create them.

When that environment is running as an active process, we call it a container. An image, on the other hand, is the template from which we create containers.

But don't confuse an image with a stopped container.

A stopped container means that a container was running and then stopped, either because of the nature of the process or because we stopped it ourselves. It still has its own container state.

An image is different. It is the template that existed before we created the container.

We can take an analogy of raw vegetables. When they are raw, sharing them is easy. Anyone can get them and use them. But when they are cooked, we eat them or perhaps store them, but not in the same manner as raw vegetables.

In a similar way, the raw vegetable is the Docker image. It's the shareable template. When it's cooked food, it's like a running container. When the cooked food is stored, it's like a stopped container.

The difference is that, with vegetables, once you cook them, you no longer have the raw vegetable. But here, with Docker images, as long as you don't delete them, you still have the image, and you can create any number of containers from it.

That's the concept of a Docker image.

So, what does an image contain? As I said earlier, an environment for our programs to run in. How do we get it?

### Ways of getting Docker images

There are two ways we can obtain Docker images.

First is simple: we download images built by others from the internet.

Second, we build our own.

#### Downloading images

Earlier, we downloaded the `hello-world` Docker image. In a fancy way, we say, "We pulled the hello-world image."

But from where?

When we don't tell Docker where to download our image from, Docker looks for it on Docker Hub by default. We can call it the marketplace of Docker images.

#### Building images

Many times, we want to design our own environment for our software.

Here, we don't have to create an environment from scratch. What does that mean?

It means we can build our own environment on top of another environment. In other words, we can download an image and, on top of that image, create our desired environment.

It will make more sense when we build a simple image ourselves.

To build an image, we have to write Docker instructions inside a file called `Dockerfile`.

Yes, it needs to be this exact name, with a capital D and all the other letters in lowercase. Don't know why, but it is what it is. And yes, no file extension either. Just `Dockerfile`.

![Creating a Dockerfile](/images/use-docker/image25.png)

Inside this file, we write Docker instructions to build an image.

As I said, we generally don't start from scratch. Mostly, we start with some base image.

For example, if my software is designed to run on Ubuntu Linux, I can define my image to use Ubuntu as its base like this:

![Dockerfile using Ubuntu as base image](/images/use-docker/image23.png)

After we build it with:

```bash
docker build -t <image:tag> <location-of-the-Dockerfile>
```

the image is created.

![Building our image with docker build](/images/use-docker/image17.png)

Let's check the images:

![Listing images including our-image:latest](/images/use-docker/image14.png)

Right there, in the third entry, is our `our-image:latest`.

Notice that it has automatically been marked as `latest`. That is called tagging.

What tag you give will determine what comes after the colon in the image name. Why do we need it? It's there to help us identify which version of an image we are using.

When we gave the `-t` option in the `docker build` command, we could have written:

```bash
our-image:latest
```

or

```bash
our-image:0.1.0
```

or something else.

So now, let's run a container from our image. When we run a container from it, it should print "hello" and exit.

![Running container from our-image](/images/use-docker/image27.png)

Fine, we created our own image using Ubuntu as its base.

But say your software is made for a certain version of Python. We can also pull a Python image directly instead of pulling Linux and then installing Python on top of it.

I will write a small Python file called `hello.py`.

![Writing hello.py](/images/use-docker/image21.png)

Now, let's write the image build command:

![Dockerfile for Python app](/images/use-docker/image6.png)

Let's build it:

![Building Python Docker image](/images/use-docker/image12.png)

Now, after we build it, we get our image. When we run a container from it, it will run our `hello.py` file and print the message "hello from universe".

![Running Python container](/images/use-docker/image31.png)

The best way to gain confidence in building images is to build some Docker images by hand and learn from mistakes.

I used to wonder why there were `CMD` and `RUN` instructions if both execute Linux commands. I read the theoretical difference, but I would forget it a few days later.

But once, when I was building an image for my application, I found that my code was not stored in the image. Only after I spun up the container was it cloning my code from the GitHub repository.

But I wanted to clone the code from the repository only when the image was being built.

Then I understood what it means to execute commands using `RUN` and `CMD`.

Spoiler alert: we use `RUN` when we want to execute commands while building an image. `CMD` specifies the default command to run when a container starts.

## Docker network and volume

I will explain two other important concepts when using Docker: Docker networks and Docker volumes.

Both Docker networks and Docker volumes are concerned with containers, not images. They have nothing to do with the image itself.

A network is obvious. When one container is running and it needs to communicate with other containers or the host machine, we need to know how to make use of Docker networking.

### Docker network

Docker makes it very easy to manage networks.

We can simply create a Docker network with:

```bash
docker network create <network-name>
```

To list the networks we have, we can use:

```bash
docker network ls
```

Say now, we have container A with our Python code and container B with our database, for example.

![Two isolated containers](/images/use-docker/image5.png)

We want to allow our Python code from container A to reach container B and vice versa, right?

This means we want to put container A and container B in the same network.

![Connecting container A and container B in the same Docker network](/images/use-docker/image7.png)

How do we do that?

When we spin up a container, either with the `docker run` command or with a Docker Compose file, we tell Docker which network to connect it to.

But before we tell Docker which network to connect to, we need to create that network.

How do we create the network, then?

There are two ways to do so. One is using the `docker network create` command, and the other is letting Docker create one itself.

**Using the `docker network create` command:**

![Creating a Docker network](/images/use-docker/image2.png)

See that long list of random numbers and letters? It is a network ID given by Docker.

We don't need to worry about it because we know the network by its name.

Here, I have given it the name `our-network`.

How do we know what network we have created? With:

```bash
docker network ls
```

![Listing Docker networks](/images/use-docker/image28.png)

**Second, let Docker create the network itself.**

This happens when we are using a Docker Compose file.

When we use a Docker Compose file to run multiple containers, we don't need to worry about creating a network with the command above.

If Docker Compose sees that the network we declared in the Compose file doesn't exist, it will create one. If it sees that the network already exists, it will use it.

Let's create a `docker-compose.yml` file:

![Docker Compose file with custom network](/images/use-docker/image11.png)

How do I memorize the syntax of Docker Compose? No need to sit and memorize it. If you forget the syntax, you can always go to the Docker Compose documentation:

https://docs.docker.com/reference/compose-file/

The progress is when we understand what each thing is doing and why.

Memorization may happen if we happen to use something frequently. Otherwise, references are always there. That's how I think, at least.

Let's check the networks:

![Docker network list showing python_our-network](/images/use-docker/image10.png)

Look at the last part, `python_our-network`.

There is `python` prefixed at the beginning. What is that? Where did it come from?

What Docker Compose does when we don't explicitly give a project name is use the project name as a prefix for the resources it creates.

Here, the first part, `python`, is our project name, and Docker Compose appends our network key, `our-network`, to it.

Now, there can be two doubts.

First one: "The `our-network` we gave above is not the network name?"

No. I also used to get confused about why Docker applied something in front of the network name.

But in reality, `our-network` is the key we use inside different services. For example, we put our `our-network` Compose network key in both services: `python-backend` and `db`.

Second one: "How did Docker decide the project name when we haven't told Docker what name to use?"

Docker Compose looks at the project directory and uses its name by default.

Let's verify with `pwd`:

![Checking current working directory with pwd](/images/use-docker/image19.png)

I was all along working inside the `python` directory, so it chose `python` as the project name.

Fine, so how do we tell Docker to use our specified name without prefixing the project name?

Simply use `name: our-network` under the `our-network` key in the top-level `networks` section.

![Setting explicit network name in docker-compose.yml](/images/use-docker/image29.png)

Let's remove all the containers and start them again to see the network list:

![Docker network list showing clean our-network name](/images/use-docker/image13.png)

There, at last, we got our network name without the project prefix.

But I think it's good to remember that when we are messing around with networks, we need to keep track of ports too.

In the above example, I didn't use port mapping because I wanted to keep things simple.

One important thing: containers on the same Docker network can communicate with each other using their container or service names and the port on which the application is listening. We don't need to publish those ports to the host machine for container-to-container communication.

But if we want to access an application from our host machine, port mapping becomes important.

Also, even if we happen to use the same network, if the application is not listening on the correct port or interface, the other application won't be able to reach it.

For further details on Docker networking, you can visit the Docker reference:

https://docs.docker.com/reference/compose-file/networks/

### Docker volume

For volumes, we need them when we want persistent data.

It means we want to have our container running an application, and we want to save the data in a certain location where it won't disappear when we remove the container.

Otherwise, we know the data inside the container will be lost when we remove it.

And why would we remove containers?

It's pretty common to remove containers when we update our images. After we update an image, we need to create new containers from that updated image. Already running containers won't update themselves. We need to replace them.

But when we destroy the old containers, we don't want our data to be gone, right?

So, why not store the data in a database, then?

Well, if we are using a managed database, I don't think it's an issue. But it's still handy when our application needs to save some files that we need later and don't want to lose along with the containers.

That's where we need Docker volumes.

But we can make our data persistent in two ways: with a volume mount or a bind mount.

What does that mean?

It's simply about asking: "Do we need our data to be managed by Docker, or do we want to control where our data is saved on our host machine?"

Talk without a demo is no good. Let's see.

#### Volume mount

Here, we are saying to Docker, "Please manage my volume yourself. I don't want to decide where I want to store my data. You just store it your way. I only want to access the data when I need it."

Docker obviously won't store those data in the container. So, where will Docker choose to store them?

First, let's create a volume mount.

Let's take an example by running MongoDB again, but this time with a volume mount.

![Running MongoDB with a volume mount](/images/use-docker/image18.png)

Notice the extra flag? We just added the `-v` flag.

It doesn't matter whether we want a volume mount or a bind mount. We need to give the `-v` option to tell Docker that we want our data outside the container.

The only difference is how we tell Docker where to store the data.

The syntax for a volume mount is:

```bash
-v <volume-name>:<inside-container-location>
```

In the above case, `/data/db` is the location inside the container where the application will dump its data.

`mongodb-data` is the volume created by Docker to store the data from `/data/db`.

Docker will create the volume in its own internal storage location, named `mongodb-data`.

Where is that location?

It's in `/var/lib/docker/volumes/` on Linux.

This is called a volume mount.

Now, if you want to change to a bind mount, that's next. Nothing much will change. Only the way we write the location outside the container will change.

We can check the list of volumes Docker created for us by using:

```bash
docker volume ls
```

![Listing Docker volumes](/images/use-docker/image4.png)

`omniroute-data` was created for another container I had run called `omniroute`.

#### Bind mount

If you say, "I don't want Docker to manage where my data are stored. I will control the path where my data will be saved on my host machine."

Why am I saying the host machine? Because we want the data to be outside the container at all costs (most of the time). Otherwise, we will lose our data along with the container when the container is removed.

How do we tell Docker that we want to use a bind mount, then?

![Running MongoDB with a bind mount](/images/use-docker/image1.png)

Same option, `-v`, but what we write after that differs.

What is the difference? A long name? No, it's the slashes (`/`).

The moment you write a path as the source after `-v`, Docker understands that you are giving it a host machine path where you want to store the data.

Where is `./mongo/data`?

If you are familiar with Linux, `.` means "here". So, right here, where I am standing, I will have `mongo/data`.

Let me run `ls` there and see:

![Checking MongoDB data files in ./mongo/data](/images/use-docker/image26.png)

Look, all those MongoDB data files are in the path I specified.

Not inside `/var/lib/docker/volumes/` or any other location managed by Docker, but exactly where I told it to store them.

That's how volume mounts and bind mounts work.

Which one should you use?

It depends. But when I think to myself, if the data belong to the application and we only interact with them through the application, not directly, then it's better to use a volume mount.

Like in this database case?

It's good to let Docker manage it because we rarely go and edit the files generated by the database ourselves.

But if it's application source code, where we use Git and all, and where we frequently need to access the files ourselves, it's good to use a bind mount.

In most cases, the code we are writing shouldn't be buried inside Docker's internal storage. We want to decide where the path for our data or files will be.

In that case, we use a bind mount.

If it's database files generated by an application, which we interact with through the application, like the MongoDB CLI or MySQL queries, let Docker handle them.

As Richard Feynman says, "What I cannot create, I do not understand."

And it seems true to me.

So next, I will go into Docker internals, creating my own toy version of Docker.
