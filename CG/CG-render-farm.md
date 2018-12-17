# Render Farm Documentation & Cheat Sheet

To see the farm, open a new terminal, type: pstat-u"*"

![1](uploads/960d2b6e9dd671fd34d8f17e7875faeb/1.jpg)

| Titles | Description |
| -------- | -------- |
| **Job ID**   | Unique job ID. Each job has his own ID. If IFD is 1000, IMG will be 1001 |
| **Task**   | Frame number  |
| **Priority**   | Goes from -150 (low priority) to 50 (highest)   |
| **Name**   | Job’s name   |
| **User**   | -   |
| **Progress**   | -   |
| **State**   | **R**: rendering **Rr**: rescheduled **E**: error **q**:queueing **w**:wait **h**:hold   |
| **ETA**   | only takes into consideration current percentage complete and the total time take so far.   |
| **Running**   | running time  |
| **Submitted / started**   | -  |
| **Queue**   | machine used to render  |
| **Slots**   | Number of CPUs allocated  |


| States | Description |
| -------- | -------- |
| **ERq** | errored |
| **Hqw** | waiting for a dependant job to finish |
| **R** | rendering |
| **Qw** | waiting for a machine to pick up on |
| **Dr** | deleting |
| **Rq** | was errored, waiting for a machine to pick up on to retry |
| **Rr** | was errored running now |


| View Renders on Farm | Description |
| -------- | -------- |
| pstat | Display just your renders |
| pstat -u “*” | All jobs currently on the farm |
| pstat -u “[user]” | Just specific user’s jobs |
| qstat | Old version of pstat.  Use if pstat erroring |
| ploop | Real time refresh of renders, automatically refreshes pstat -u "*"|


| View Render Log | Description |
| -------- | -------- |
| qlog -j [jobID] -f [frame] | Display render log for JOB and FRAME |

	
> If you get an error like “ @ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @ “, delete: "/users/[user]/.ssh/known_hosts"

> If you have to enter your password, run this in a terminal: “/software/bin/ssh-key-etc”

| Delete Renders From Farm | Description |
| -------- | -------- |
| qdel [jobID] | delete a specific job |
| qdel -u “[user]”  | delete all jobs by a user |
| qdel [jobid] -t [task] | delete a specific frame task is usually frame # |
| qdel -f [jobID] | force delete |

| Resubmit a frame | Description |
| -------- | -------- |
| eqresubmit -j [jobid] -r [frame | Resubmit a single or multiple frames (fr ex: 1001,1003-1005:1,1020) |

| Change Priority | Description |
| -------- | -------- |
| qalter -p -90 [job id]] | change the priority to -90.  +150 is high -150 is low |


| Change # of processors a job is slotted to use | Description |
| -------- | -------- |
| qalter -pe pe1 [#] [jobID] | change a job to use # of CPUs. Fewer CPUs is more likely to pick up a machine. |

| Re-try an Errored Job | Description |
| -------- | -------- |
| qmod -c [jobID] | -- |
| qmod -cj [jobID] | -- |


| Release a Task That is HQW status | Description |
| -------- | -------- |
| qrls [jobID] | -- |

| Reschedule a Job | Description |
| -------- | -------- |
| qmod-rj[jobID] | -- |
| qmod-rj[jobID] -t[task] | -- |

| See All Machines on the Farm | Description |
| -------- | -------- |
| qhost | -- |
| dead-nodes | Shows boxes that aren’t responding or maybe off |

| See total memory usage on a current task | Description |
| -------- | -------- |
| qstat -j [jobid] / grep [task] | -- |

| Exclude workstations from the potential render pool | Description |
| -------- | -------- |
| qalter -q "cg.q@render*" [job id] | -- |
| qalter -q “cg.q@render-01” [job id] | Would ONLY pick up on render-01 |

| Change memory reservations of a job | Description |
| -------- | -------- |
| qalter -l centos7=1,lic_mantra=1,mem_free=42G  [job id] | -- |




> More information about grid engine: http://gridscheduler.sourceforge.net/htmlman/manuals.html

IN PROGRESS https://docs.google.com/document/d/1WHuYS5uPvBnMrALeiFI_OZ24Zhd2Ij4lK6OUsT6F3QU/edit

-----

# sftools

Command line tools for Artists

## Render Farm Management

### qplay

Quick access to the rendered sequence for a given job id. Sequence is loaded in RV for review

**Usage:**
 - qplay [job_id]
 - qplay 12345

### qreport

This tool will generate a report for a running or complete job. Where-as pstat shows only currently running tasks, this will show both running, queued and completed tasks making it easier to check overall progress of a single job

Usage:
* qreport [job_id]
* qreport 12345
* qreport seq_sh010_light_main_v001.*
* qreport img.seq_sh010_*
* qreport -h (print help)

#### Per Frame Report

This will print a report on all frames in each sequence with the following info:

* **Frame** - each task in the job
* **Progress** - Green if done, magenta if running and grey for waiting tasks
* **CPU Time** - In normalised cpuhrs, so not dependent on submission slots
* **Pixel Coverage**  - the percentage of screen space with rendered pixels
* **CPU Time / pixel **- The CPU time in secs for each populated pixel
* **RAM Peak** - The maximum memory used for the task (GB)
* **I/O** - The data read and write total for the task (GB)
* **exr** - Is the exr found on disk?
* **exr valid** - Is the exr a valid file?
* **ifd** - Is the ifd still on disk?
* **checkpoint** - Is the checkpoint file on disk? (can a failed/aborted task be resumed?)

There are also some stats for the entire job:

* **Render Metrics** - minimum, average and maximum values for cpu, pixel time,  ram and I/O
* **Summary**
  - Total cpu time for the entire job. This is a very important value for render forecasting 
  - Frames complete
  - Percentage complete

Resubmission info:

* **Bad Frames** - List of frames that are not valid exrs
* **Missing frames** - List of frames missing from the expected complete sequence
* **Resubmit Command** - The prefilled eqresubmit command with all missing or bad frames
* **Play output in RV** - play sequence in RV command (remember you can also get this with qplay)

(^picture)

#### Summary Mode

If you just want the render metrics for the complete job or set of jobs, then you can use the -s flag to get a shortened print out and a summary at the end.

Usage:
- qreport img.velo_sh030_light_main_v023.* -s

(^picture)

The Summary at the bottom gathers all average stats for each pass

(^picture)

It then prints out the paths for each renderpass and a single rv command to review them all in one session

(^picture)

#### Graphs

There is also an extra flag (-g) you can give the command to get a set of render metrics graphs

Usage:
*  qreport [job_id] -g
*  qreport 12345 -g


(^picture)


insert images https://docs.google.com/document/d/1Kn9wlVLBfnzdU2dhUWwi_D_kV92AV6fysJWG2m_O2ig/edit#


