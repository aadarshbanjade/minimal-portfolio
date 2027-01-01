+++
date = '2026-12-25T16:02:00+05:45'
draft = false
title = 'Can I actually recover my data?'
+++

*Previously in the homelab series: [Getting my homelab online](/posts/homelab/) and [Moving beyond Linkding: Self-hosting Immich](/posts/moving-beyond-linkding-self-hosting-immich/).*

I had decided to use an external HDD to back up my homelab data. Now I needed to choose a backup tool.

I came across two options: Restic and Borg.

Borg is written in Python and C, while Restic is written in Go. But how does that help me decide which one to use? The language a tool is written in isn't necessarily the most meaningful factor when choosing backup software.

The difference that mattered more to my use case was storage backend support.

Restic supports multiple storage backends, from local storage to object storage and cloud providers. Eventually, when I upgrade my storage, I'll probably need multiple storage locations anyway.

I didn't see a compelling reason to choose Borg over Restic for my current requirements. So, let's use Restic.

## Preparing the external HDD

Installing Restic was simple:

```bash
sudo apt install restic
```

I read the documentation to understand the basic workflow. Restic uses a repository to store backups, including the data and metadata needed to manage them.

I needed to initialize the repository on the external HDD because that's where I wanted the backups to live.

First, I mounted the drive to see what was already there. It contained Ventoy and an operating system I had used long ago but had since abandoned.

![Inspecting existing contents on the external HDD](/images/homelab/image56.png)

Nothing useful. Time to wipe it.

I used the Proxmox GUI to create a GPT partition table and an ext4 filesystem.

I also wanted to encrypt the entire disk. Restic encrypts its repository, but I still wanted full-disk encryption so someone who stole the HDD couldn't simply inspect its contents.

![Partitioned external HDD in Proxmox](/images/homelab/image77.png)

I installed `cryptsetup` and started setting up encryption.

![Installing cryptsetup and running LUKS format](/images/homelab/image43.png)

Initially, the command complained that the device was still in use. I suspected it was mounted because I had created a directory for it earlier through Proxmox. I checked and unmounted it.

![Finding and unmounting the busy device](/images/homelab/image1.png)

Then I tried again.

It worked.

![Successful LUKS encryption setup](/images/homelab/image47.png)

The disk was encrypted, with the toughest passphrase in the world.

## Initializing the Restic repository

After encrypting the disk, I opened it, formatted the partition as ext4, mounted the filesystem, and initialized the Restic repository.

![Opening the LUKS volume and formatting as ext4](/images/homelab/image63.png)

![Mounting the encrypted drive](/images/homelab/image31.png)

![Navigating to the mounted backup directory](/images/homelab/image46.png)

```bash
restic -r /mnt/backup/apps init
```

![Initializing the Restic repository](/images/homelab/image30.png)

There we go. The repository was initialized.

And yes, I used the second most powerful passphrase in the world.

Now I needed to back up the application data.

The basic command looked like this:

```bash
restic -r /mnt/backup/apps backup /path/to/immich /path/to/linkding
```

Both applications could use the same repository.

## Where should Restic run?

There was another architectural decision to make.

Should I run Restic on Proxmox, where the external HDD was connected, or inside the Debian VM where the application data lived?

If I ran it inside the VM, I would need to expose the HDD through NFS. But I thought it made more sense to run the backup command closer to the data source.

The application data was already inside the Debian VM. So I decided to run Restic there and share the backup location from Proxmox through NFS.

First, I installed the NFS server on Proxmox and configured `/etc/exports` to share the mounted HDD.

![Installing NFS server on Proxmox](/images/homelab/image80.png)

![Configuring /etc/exports on Proxmox](/images/homelab/image41.png)

Then I refreshed the exports:

```bash
exportfs -rav
```

![Refreshing NFS exports](/images/homelab/image67.png)

I installed the NFS client in the Debian VM, mounted the shared directory, and checked whether it was accessible.

It was.

![Installing NFS client in Debian VM](/images/homelab/image69.png)

![Mounting NFS share inside Debian VM](/images/homelab/image37.png)

## The ownership problem

I configured Restic to use the mounted NFS directory.

But the first backup attempt failed because of a permission issue.

![First Restic backup attempt failing with permission error](/images/homelab/image68.png)

I checked the user ID of the `apps` user inside Debian. It was `1001:1001`.

![Checking UID and GID of the apps user](/images/homelab/image70.png)

So I went back to Proxmox and changed the ownership of the backup repository to match:

```bash
chown -R 1001:1001 /mnt/backup/apps
```

![Changing ownership of the backup repository on Proxmox](/images/homelab/image7.png)

I ran Restic again.

It worked.

![Restic backup succeeding](/images/homelab/image19.png)

Well, mostly.

One source file still couldn't be read. I ran the command with verbose output to find out why.

![Verbose Restic output showing unreadable file](/images/homelab/image81.png)

The problematic directory was owned by UID `999`, with root as its group. It was probably created by the Immich container.

![Checking ownership of the unreadable directory](/images/homelab/image28.png)

I could have run Restic with `sudo`, but I was thinking about automation later. It would be easier if the backup could run as the `apps` user.

Then I stopped and questioned what I was doing.

Why was I trying to back up this directory in the first place?

It appeared to be part of the live PostgreSQL data directory. I shouldn't casually change ownership of files managed by the database container just to make my backup command work.

For the database, I needed a proper database dump rather than blindly copying the live database files.

So I went back to Immich to see how it handled database backups.

## Immich database dumps

After a little research, I found that Immich supports automatic database dumps in its backup directory.

I checked the directory. It existed, but it was empty. Maybe the scheduled backup hadn't run yet.

![Checking Immich backup directory](/images/homelab/image18.png)

![Empty Immich backup directory](/images/homelab/image11.png)

I initially thought that meant I didn't need to do anything.

But I wanted to test it myself.

I went to the administration panel and manually created a database dump through the job queue.

![Triggering manual database dump in Immich admin panel](/images/homelab/image55.png)

Then I checked the backup directory again.

There it was.

![Database dump present in Immich backup directory](/images/homelab/image23.png)

The dump had been created successfully. I ran Restic again so that the new database dump would be included in the repository.

![Running Restic backup after database dump](/images/homelab/image26.png)

I also checked the contents through the mounted NFS directory, from Proxmox, and using `restic ls`.

![Checking Restic repository via NFS mount](/images/homelab/image32.png)

![Checking Restic repository from Proxmox](/images/homelab/image16.png)

![Listing snapshot contents with restic ls](/images/homelab/image2.png)

The backup was there.

![Snapshot verified in Restic](/images/homelab/image60.png)

But checking that files exist in a repository isn't the same as knowing that I can recover the application.

I wanted to test the backup for real.

## Testing the restore

I decided to run a second Immich instance and restore the backup into it.

I didn't want to mess with the existing instance, so I created a separate testing directory and copied the Docker Compose file and `.env` file there.

I modified the configuration to make sure the test instance wouldn't interfere with the running one.

First, I changed the host port. Then I changed the upload location.

![Changing host port for the test Immich instance](/images/homelab/image36.png)

![Changing upload location for the test instance](/images/homelab/image74.png)

I also had to rename the container names. I had initially forgotten about those.

![Container name conflict error](/images/homelab/image15.png)

After making the changes, I started the second instance.

```bash
docker compose -p immich-test up -d
```

![Starting the test Immich instance](/images/homelab/image5.png)

It started successfully.

I checked its IP and opened the web interface. It was running, and the instance was empty, exactly as expected.

![Empty test Immich web interface](/images/homelab/image53.png)

There was even a restore-from-backup option in Immich itself. Haha.

![Restore from backup option in Immich](/images/homelab/image25.png)

Now it was time to put the backed-up data into the test instance.

I restored the Restic snapshot into a temporary directory and copied the relevant data into the test setup.

My first attempt didn't work.

I checked the paths and eventually realized I had configured the upload location incorrectly. I had forgotten to append `library` to the path.

![Inspecting restored directory structure](/images/homelab/image79.png)

The restored directory structure contained a `library` directory, and Immich expected the upload location to point to that directory, not its parent.

I corrected the configuration, brought the test containers down, and started them again.

This time, the paths were correct.

![Restarting test containers with corrected upload path](/images/homelab/image9.png)

## The moment of truth

I opened the test Immich instance and selected the database restore option.

![Opening test Immich web interface](/images/homelab/image82.png)

It asked me to restore a database backup.

![Selecting database backup to restore](/images/homelab/image59.png)

I selected the backup and let it run.

![Running the database restore](/images/homelab/image49.png)

I wasn't sure what would happen next.

![Waiting for restore completion](/images/homelab/image48.png)

Then it worked.

![Immich discovering restored data](/images/homelab/image75.png)

![Restore completed](/images/homelab/image62.png)

The profiles came back. The data was there. I checked whether the users had been restored too.

And yes, they were there.

My brother's account was there too.

![Restored profiles and user accounts in test Immich instance](/images/homelab/image13.png)

So the backup was successful.

Haha. That was a satisfying moment.

This was more meaningful than simply running `restic check` and seeing that the repository was healthy. I had restored the application into a separate instance and verified that the data and user accounts were present.

I still have more work to do before I can be fully confident in the backup system, but at least I know the recovery process works.

## What's next?

There are a few things I still need to automate.

First, whenever I shut down or restart the Linux machine, I have to manually unlock the encrypted HDD and mount it again. I need to make sure that process is handled properly.

Second, I need to automate the Restic backup itself.

I also need to make sure the NFS mount is available before the backup runs. I don't want Restic writing to an ordinary local directory just because the external HDD isn't mounted.

Eventually, I want to fulfill the 3-2-1 backup strategy by adding an off-site copy in the cloud.

For now, I have an encrypted external HDD, a Restic repository, and a successful restore test.

I can be a little more confident about storing my family's photos and memories in Immich now.

But there's still work to do.

---

*Next in the homelab series: [Automating Backups](/posts/automating-backups/).*
