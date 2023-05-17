## Introduction
Compute Canada (Digital Research Alliance of Canada) part of Canda's high-performance compute (HPC) system. Their computing clusters are used for processing large datasets, especially NGS data, with reasonable efficiency -- as compared to our personal devices. Users can access this service from any computer with internet access. This document provides details on basic setup and usage. For more detailed documentation, check the [Official Digital Research Alliance of Canada (AllianceCan) Documentation](https://docs.alliancecan.ca/wiki/Technical_documentation).

## Table of contents
* [Preamble](#preamble)
* [Setting up an account](#setting-up-an-account)
* [Logging in](#logging-in)
* [The directories](#the-directories)
  * [Home](#home)
  * [Projects](#projects)
  * [Scratch](#scratch)
  * [Nearline](#nearline)
* [Jobs](#jobs)
* [The `SLURM` scheduler](#the-slurm-scheduler)

## Preamble
For working in Compute Canada, it is recommended to use a Unix system -- for lab purposes, this is probably Windows Subsystem for Linux (`WSL`).

There are many clusters set up across Canada with different purposes which will be explained below. For the purposes of this document, `cedar` will be used, unless otherwise specified. The `cedar` cluster is located at Simon Fraser University and is suitable for a variety of workloads. For more information about the `cedar` cluster, check the [Official AllianceCan Documentation](https://docs.alliancecan.ca/wiki/Cedar).

## Setting up an account
All students and non-faculty must be approved/sponsored by a faculty member with a Compute Canada allocation (i.e., the `SPONSOR`). For our purposes, contact our lab's scientific director for approval and for their CCI number (example: abc-123-01).

**When signing up, remember to use your institutional email for your account.**

Register for an account with this link to [official Digital Research Alliance of Canada](https://ccdb.computecanada.ca/account_application).
If you need additional assistance, contact the current head of the bioinformatics department.

## Logging in
To log in, navigate to Unix-based terminal and enter the following command:
```
ssh -Y <username>@cedar.computecanada.ca
```

## The directories
### Home
```
~/
```
This is the user's main directory. If you are familiar with `Unix`-based filesystems, this is the home directory.

### Projects
```
~/projects
```
This is where the Sponsor accounts main allocation. Although every user sponsored by the `SPONSOR` account will be displayed, you may not have access to them. This directory is intended for projects in progress and files that must be readily accessed.

### Scratch
```
~/scratch
```
This is the the scratch work directory for tests and scratch work. **Files in this directory will be deleted periodically.**

### Nearline
```
~/nearline
```
This directory is intended for long-term storage and archiving. Files in this directory do not count towards the allocated storage quota. Access to these files, however, is much slower so this directory is definitely not intended to be used with on-going projects.

## Jobs
A job is a text file of commands that will be processed with your computing cluster of choice. Note that these files are ever-so-slightly different in construction than a regular bash (`.sh`) file. Look below at the `SLURM` scheduler for some in

## The `SLURM` scheduler
This is an example of using the `SLURM` scheduler. 
```
#!/bin/bash
#SBATCH --account=def-<SPONSORNAME>
#SBATCH --time=00:01:00
#SBATCH --job-name=test
#SBATCH --output=%x-%j.out
echo 'Hello, world!'
```

```
sbatch <jobfile.sh>     # submit job file to SLURM scheduler
squeue -u <username>    # what jobs are currently queued/running for a specific user
sshare -U <username>    # check the share usage for a specific user
scancel <jobid>         # cancel a specific job
scancel -u <username>   # cancel all queued and running jobs for a specific user
sacct -j <jobid> --format JobID,ReqMem,MaxRSS,Timelimit,Elapsed   # checked completed job resource usage
```
## Introduction
Compute Canada (Digital Research Alliance of Canada) part of Canda's high-performance compute (HPC) system. Their computing clusters are used for processing large datasets, especially NGS data, with reasonable efficiency -- as compared to our personal devices. Users can access this service from any computer with internet access. This document provides details on basic setup and usage. For more detailed documentation, check the [Official Digital Research Alliance of Canada (AllianceCan) Documentation](https://docs.alliancecan.ca/wiki/Technical_documentation).

## Table of contents
* [Preamble](#preamble)
* [Setting up an account](#setting-up-an-account)
* [Logging in](#logging-in)
* [The directories](#the-directories)
  * [Home](#home)
  * [Projects](#projects)
  * [Scratch](#scratch)
  * [Nearline](#nearline)
* [Jobs](#jobs)
* [The `SLURM` scheduler](#the-slurm-scheduler)
* [Useful commands](#useful-commands)

## Preamble
For working in Compute Canada, it is recommended to use a Unix system -- for lab purposes, this is probably Windows Subsystem for Linux (`WSL`).

There are many clusters set up across Canada with different purposes which will be explained below. For the purposes of this document, `cedar` will be used, unless otherwise specified. The `cedar` cluster is located at Simon Fraser University and is suitable for a variety of workloads. For more information about the `cedar` cluster, check the [Official AllianceCan Documentation](https://docs.alliancecan.ca/wiki/Cedar).

## Setting up an account
All students and non-faculty must be approved/sponsored by a faculty member with a Compute Canada allocation (i.e., the `SPONSOR`). For our purposes, contact our lab's scientific director for approval and for their CCI number (example: abc-123-01).

**When signing up, remember to use your institutional email for your account.**

Register for an account with this link to [official Digital Research Alliance of Canada](https://ccdb.computecanada.ca/account_application).
If you need additional assistance, contact the current head of the bioinformatics department.

## Logging in
To log in, navigate to Unix-based terminal and enter the following command:
```
ssh -Y <username>@cedar.computecanada.ca
```

## The directories
### Home
```
~/
```
This is the user's main directory. If you are familiar with `Unix`-based filesystems, this is the home directory.

### Projects
```
~/projects
```
This is where the Sponsor accounts main allocation. Although every user sponsored by the `SPONSOR` account will be displayed, you may not have access to them. This directory is intended for projects in progress and files that must be readily accessed.

### Scratch
```
~/scratch
```
This is the the scratch work directory for tests and scratch work. **Files in this directory will be deleted periodically.**

### Nearline
```
~/nearline
```
This directory is intended for long-term storage and archiving. Files in this directory do not count towards the allocated storage quota. Access to these files, however, is much slower so this directory is definitely not intended to be used with on-going projects.

## Jobs
A job is a text file of commands that will be processed with your computing cluster of choice. Note that these files are ever-so-slightly different in construction than a regular bash (`.sh`) file. Look below at the `SLURM` scheduler for some commands you may want to consider.

## The `SLURM` scheduler
This is an example of the generalized header that you would use in a job file to send to the `SLURM` scheduler. 
```
#!/bin/bash
#SBATCH --account=def-<SPONSORNAME>
#SBATCH --time=00:01:00
#SBATCH --job-name=test
#SBATCH --output=%x-%j.out
echo 'Hello, world!'
```

## Useful commands
```
sbatch <jobfile.sh>     # submit job file to SLURM scheduler
squeue -u <username>    # what jobs are currently queued/running for a specific user
sshare -U <username>    # check the share usage for a specific user
scancel <jobid>         # cancel a specific job
scancel -u <username>   # cancel all queued and running jobs for a specific user
sacct -j <jobid> --format JobID,ReqMem,MaxRSS,Timelimit,Elapsed   # checked completed job resource usage
```
