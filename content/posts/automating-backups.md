+++
date = '2027-01-01T08:45:52+05:45'
draft = true
title = 'Automating Backups'
+++

# Automating backups
First, i need to decide which tool I use for backup. There are two tools that i came across. Cron job, and systemd timers. When i looked the tradeoff, cron job is simpler, quick to edit, and can run in other operating system even without systemd, which means, it's portable too, while if i choose systemd, i give up simplicity and portability, but gain more control for my needs like dependencies on nfs mount and all. What is my need? I have encrypted hard disk, which needs to open, and mount to a path, and nfs server should be running before the restic backup tries backup to the mount. If i use cron for this, i have to do more scripting to tell when to wait when to run and all. But if i use systemd, it is more tightly integreated with the linux system, and will require me to have less scripting. I think systemd make sense for my use case. I don't want to run my homelab in macos or windows, or operating system with no systemd later, so portability isn't an issue too. 

Let's setup systemd.

Wait, but where do i set it up? In proxmox server, or my app server? Since the backup is supposed to be running from app server ( closer to the data source ), it make sense i make the systemd timer and the script there too. Let's go with the app server then.
