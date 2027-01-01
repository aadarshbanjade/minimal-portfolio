+++
date = '2027-01-01T08:45:52+05:45'
draft = false
title = 'Automating Backups'
+++

*Previously in the homelab series: [Getting my homelab online](/posts/homelab/), [Moving beyond Linkding: Self-hosting Immich](/posts/moving-beyond-linkding-self-hosting-immich/), and [Can I actually recover my data?](/posts/can-i-actually-recover-my-data/).*

First, I need to decide which tool I should use for backups. There are two tools that I came across: cron jobs and systemd timers.

When I looked at the trade-offs, cron seemed simpler, quicker to edit, and more portable. It can run on other operating systems even without systemd. On the other hand, if I choose systemd, I give up some simplicity and portability but gain more control, like managing dependencies on NFS mounts and other services.

What do I actually need?

I have an encrypted hard disk that needs to be unlocked and mounted. The NFS server should also be running before Restic tries to back up data to that mount. If I use cron for this, I would need additional scripting to handle when to wait and when to run the backup. But systemd is more tightly integrated with Linux, so I can manage most of this without writing extra scripts.

I think systemd makes more sense for my use case. I don't plan to run my homelab on macOS, Windows, or an operating system without systemd later, so portability isn't really an issue either.

Let's set up systemd.

Wait, but where should I set it up? On the Proxmox server or my apps server?

Since the backup is supposed to run from the apps server, which is closer to the data source, it makes sense to create the systemd service and timer there too. Let's go with the apps server.

There are two files I need to create. First, I'll focus on getting Restic to run automatically. For this, I need to create a `.service` file inside `/etc/systemd/system/`.

![Restic backup systemd service unit file](/images/automating-backups/file-533fbd53cfc554aaa97eec855c787b8f.png)

This is the systemd unit file for the backup. It seems straightforward and easy to understand.

Next, I want to execute this service at a certain time. For that, I need to create a separate file called `.timer`.

But when should it run?

Immich already creates database dump files automatically. However, this happens internally, so I can't directly make the systemd service depend on that operation.

The simple approach is to let Immich create its dump at 2 AM and schedule Restic to run at 3 AM. But is that reliable? I don't think so. Ideally, the backup should run only after the dump has finished, triggered by the actual event rather than just waiting for a specific time.

The question is: how much trouble would it take to implement that?

Let's not overengineer this. Immich will only be used by my family, with a maximum of five people. I don't think creating the dump will take more than an hour. So I'll schedule the backup for 3 AM for now. If something breaks or I need to make it event-driven later, I'll do that. For now, a timer is enough.

Let's create the `restic-backup.timer` file.

![Creating restic-backup.timer](/images/automating-backups/file-217dcd2a18ac1a9c9c7248aa3a293acf.png)

Here we are. `OnCalendar` tells systemd to run the timer at 3 AM. `Persistent=true` tells systemd to keep track of the last time the timer was triggered and catch up if it missed a scheduled run, for example, when the machine was powered off.

The `WantedBy` section tells systemd which target should pull in the timer when it is enabled. I want the timer to start automatically when the system boots, so I kept `timers.target` there.

![restic-backup.timer configuration](/images/automating-backups/file-16b7d0892c7fd68e7c0b62775a1e3a67.png)

Let me enable the timer with:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now restic-backup.timer
```

Here, `enable --now` means enabling and starting the timer. Enabling means it will automatically start when the system boots, while starting means it begins running immediately. I don't need to manually start it every time anymore.

![Enabling and starting restic-backup.timer](/images/automating-backups/file-25c779146b3ce6c12728b40b7bb0bd88.png)

Let's check the status of the timer:

![Checking restic-backup.timer status](/images/automating-backups/file-ea4d078b53d4e79de718a36a635d876b.png)

Now, let's check when it's going to run next:

![Listing systemd timers showing UTC schedule](/images/automating-backups/file-a3930d16ec5bf0f713210d5edf417f5d.png)

It says 22 hours, but the time is in UTC. I need to change the timezone to my local timezone, Asia/Kathmandu, because Immich is also configured to use that timezone.

I'm pretty sure this is due to the timezone configured on my Debian VM. Let me check:

![Checking current timezone on Debian VM](/images/automating-backups/file-81d225347063573c73615a3772c51c41.png)

As expected. Let's change it to my timezone:

![Setting timezone to Asia/Kathmandu](/images/automating-backups/file-c6b7114008ad6f6709a75acf8e756e24.png)

Let me check the timer again:

![Checking systemd timer with Asia/Kathmandu timezone](/images/automating-backups/file-b70fc38b3b6bca066d884c3d0f275694.png)

There we go. `+0545` means it's using Asia/Kathmandu time. The 16 hours remaining also makes sense, since it was around 10 AM when I ran the command and wrote this section.

Now it's time to test.

Wait, before testing, I remembered that I need to provide the password for the Restic repository. I'll keep it in a password file and pass its location through an environment variable. Putting the password directly in the service unit file isn't good practice.

![Creating Restic password file in /etc/restic](/images/automating-backups/file-b86824564f93e10e7be1ea83e89c0c2a.png)

Here, I created a password file inside `/etc/restic` and changed its permissions to `chmod 600`. This means only its owner, which is the `apps` user, can read and write to it. Everyone else has no permissions. I've already put the credentials in the file, which I won't show for sure haha.

Now, let's modify the service file so it can use the password file:

![Updating restic-backup.service with password file](/images/automating-backups/file-c42fd2ae20d3be59328924bf148a5813.png)

Here we go. Let me reload the systemd configuration:

```bash
sudo systemctl daemon-reload
```

Now it should work. Let me run the service and check it.

![Service run failing with NFS permission error](/images/automating-backups/file-bd93e0fe0a92728cfa817a02a74a1cb3.png)

Ah, I got a permission error. I remember this is probably related to `root_squash`.

Last time, we fixed this by making the `apps` user the owner of the repository (UID/GID 1001). This means I need to make the Restic backup command run as the `apps` user, not as root, which is what it does by default.

This is an intentional NFS security behaviour. Being root on one server doesn't mean you automatically get root access to files on another server through NFS. Makes sense.

Let me edit the `/etc/systemd/system/restic-backup.service` file:

![Setting User=apps in restic-backup.service](/images/automating-backups/file-3d076f7822b85fa127051a09df762ce8.png)

Let's see now. But first, `sudo systemctl daemon-reload`, then:

![Service failing because apps user cannot access /etc/restic](/images/automating-backups/file-4c16235426b284452b1f5f99966b62c1.png)

Oh yes, of course. The `apps` user doesn't have access to `/etc/restic`. I need to give it ownership of the directory and the password file:

![Checking /etc/restic ownership](/images/automating-backups/dyn-1ddec618218d37bd869c89e51deaacf1.png)

As expected, the directory is owned by root.

Let's give the `apps` user ownership with:

```bash
sudo chown -R apps:apps /etc/restic
```

Everything inside `/etc/restic` will now be owned by the `apps` user. That makes sense.

Now it should work:

![Restic backup running with error on postgres/19](/images/automating-backups/file-317170d7bf360a89db93ad72771119c7.png)

Yeah, the `19` folder doesn't need to be backed up. We already figured this out in our previous work. Immich creates its own database dumps, so we don't need to back up the `postgres/19` directory as well.

Since Restic was reporting an error because it couldn't read that directory, I'll exclude it when running the backup. Let me modify `/etc/systemd/system/restic-backup.service`:

![Excluding postgres/19 in restic-backup.service](/images/automating-backups/file-36ab29b418c847d91489f3d0feb794ea.png)

Let me reload the systemd configuration and check again:

![Restic backup service succeeding](/images/automating-backups/file-64cbc8b29e844fbaca18f23ed3849b5a.png)

Finally, it's done. The backup is working, and when the timer triggers, it will run automatically too.

## Automating disk unlocking and mounting

Next, I need to automate unlocking the hard disk and mounting it.

Where should this run? Since the HDD is owned by the Proxmox server, it makes sense to configure it there.

Do I need a Bash script for this? Not yet. I just need to unlock the HDD using a keyfile and mount it. The NFS server already does the rest by making the storage available to the apps server. We set that up in a previous lab.

I also want the encrypted disk to unlock itself rather than requiring me to enter the passphrase on every boot. So I'll create a keyfile on Proxmox, make sure it's accessible only by root, and add that keyfile as an additional unlock method for the LUKS volume.

![Creating LUKS keyfile on Proxmox](/images/automating-backups/file-0964ff9aefb1af5be5c41b887d3f7b6b.png)

Now, adding the keyfile to my LUKS volume:

![Adding keyfile to LUKS volume](/images/automating-backups/file-ba71d1d64284bc12f0eb5c56d554b108.png)

There we go. Now this keyfile will act as an additional unlock method. Linux already provides native support for automatically unlocking LUKS volumes during boot using a keyfile.

Let's add an entry to `/etc/crypttab`:

![Adding LUKS entry to /etc/crypttab](/images/automating-backups/file-ed9843250ec321879a75ca8a926ed565.png)

I got the UUID of my disk using:

```bash
blkid /dev/sda1
```

Next, I need to configure `/etc/fstab` to mount the unlocked device automatically:

![Adding mount entry to /etc/fstab on Proxmox](/images/automating-backups/file-d9ee1c49e06499bc33615c9214995bc9.png)

This tells Linux to mount the unlocked LUKS device at `/mnt/backup`, using the ext4 filesystem.

The `0 2` at the end means that the filesystem won't be included in the legacy `dump` backup utility, and that `fsck` should check it after the root filesystem has been checked during boot. We could also disable the filesystem check by using `0 0`.

Now it's test time. Let me reboot the system and see if the disk unlocks itself.

The CLI dropped into emergency mode. After debugging and researching, I found out that I needed to install the `systemd-cryptsetup` package. After installing it, the disk unlocked and mounted automatically at `/mnt/backup`.

Next, I also need to make the apps server automatically mount the NFS share at `/mnt/backup` on its side.

Let's add an entry to `/etc/fstab` on the apps server:

![Adding NFS mount entry to /etc/fstab on apps server](/images/automating-backups/file-e137561caa1d1d1ca0ed7269ebed9e64.png)

Now it's done. When the VM starts, it should automatically mount the NFS share at `/mnt/backup` on the apps server too.

Let me reboot the apps server and check:

![Verifying automatic NFS mount after reboot](/images/automating-backups/dyn-e1bdb2aa0279a9ec05622da1ddb5a165.png)

That's good.

## Automating the apps server startup

Now, the final part of automation: making the apps server start automatically.

When I start my homelab, Proxmox boots up, but the Debian apps server doesn't. I have to manually start it using `qm start 100` (100 is the VM ID) in the Proxmox CLI, or start it through the Proxmox web interface.

Proxmox provides this functionality out of the box:

![Configuring VM start at boot with 30s delay in Proxmox](/images/automating-backups/file-e0c50d401223823fdb36b11db1e0d7af.png)

The Proxmox documentation recommends configuring a delay before starting guests, especially when they depend on external resources such as NFS. So I set the delay to 30 seconds, just to be on the safe side.

Now, it's fully automated.

Unless something breaks next time, I think I'll let the homelab rest here. There's more I could do, but I'm now planning to study machine learning systems, which is where my interest has been moving lately.

For the next four months of 2027, I'll be studying machine learning systems using [MLSysBook](https://mlsysbook.ai/). After that, I'll see what projects I want to work on.

Until then, machine learning systems will get my time and energy.
