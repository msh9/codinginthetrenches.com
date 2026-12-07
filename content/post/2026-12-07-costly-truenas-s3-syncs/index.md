+++
tags = ['tips', 'using software', 'cloud computing']
categories = ['Projects']
description = "How to, for now, provide arguments directly to rclone on TrueNAS scale 25.x"
summary = "How to, for now, provide arguments directly to rclone as TrueNAS Scale v25.x"
author = "Michael Hughes"
date = 2026-12-07
title = "Cheaper rclone AWS S3 COPY & SYNC on TrueNAS Scale v25.x" 
[params]
    math = false
+++

I have a small server at home that hosts photos, music, videos, and other sundries. I have scheduled backups of this data because some of it, photos in particular, is precious to me. My strategy loosely follows the [3-2-1 rule](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/back-up-business-data), with the primary copy living on my home server and two copies stored in different offsite locations, Google Cloud Platform (GCP) storage and AWS S3.

My server runs TrueNAS Scale (hereafter just TrueNAS) which has worked well for my simple needs over the years. The rest of this post is about one nitpick I have with how backups are handled. Under the covers TrueNAS uses [rclone](https://rclone.org/) to handle the actual act of moving files to remote severs. Rclone has a wide array of behavioral configuration options that vary with the type of remote server(s) being used. I use GCP and AWS S3 for backup. S3 requires some specific configuration to avoid wasteful (that cost money) transactions. I will not repeat rclone's manual here, [please see more detail about the issue there](https://rclone.org/s3/#reducing-costs). 

Without the additional configuration rclone's behavior is safe (with regard to data) but expensive. The right configuration depends on your particular needs for moving data to S3. In my case, I needed to provide two additional arguments to rclone, `--update --use-server-modtime`. There is no obvious way to do this because TrueNAS' developers [do not want to allow end users](https://forums.truenas.com/t/custom-advanced-parameter-function-for-rclone-cloud-sync/63127/11) to [provide open ended](https://forums.truenas.com/t/rejected-unlock-rclone-cloud-sync-tasks-s-full-power-custom-parameters-in-gui/11872) [configuration](https://forums.truenas.com/t/not-accepted-feature-request-expose-backup-dir-option-of-rclone-in-cloudsync-tasks/47648/3) to [rclone](https://forums.truenas.com/t/not-accepted-add-a-show-command-button-to-rsync-task-creation/10118/2).

> Aside: TrueNAS' development team seems to take this position of completely wrapping rclone because TrueNAS is supposed to be appliance software. I can understand the train of thought, but it strikes as wrongheaded for something like rclone that supports a huge amount of configurations option, many for specific situations like this with S3.

There is a workaround for now though. The configuration store for TrueNAS cloudsync jobs can be updated directly and does include a field for arguments passed to rclone. [This is the TrueNAS API reference for the below commands.](https://api.truenas.com/v25.10/api_methods_cloudsync.html) To do this,

{{<figure src="web-shell.png" alt="opening the truenas web shell">}}

1. Go to the TrueNAS web shell (or login remotely)
2. Run ```midclt call cloudsync.query```
  * This results all of the currently existing cloudsync jobs on the host. Get the id numbers for the jobs that need the extra arguments.
3. For each job that needs a change run ```midclt call cloudsync.update <id> '{"args": "--update --use-server-modtime"}'```
  * Replace `<8>` with your ids from #2 as needed.

Finally, note well that the linked API reference indicates that updating 'args' is slated for removal. This would be extremely annoying but for now it seems to work.