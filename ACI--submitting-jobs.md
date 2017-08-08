1. First you need to create a `.pbs` file. Here is an example

---
```
#!/bin/bash
#PBS -l nodes=1:ppn=8
#PBS -l walltime=48:00:00 
#PBS -l pmem=32gb
#PBS -j oe
#PBS -A open
#PBS -m ea 
#PBS -M <YOUR-PSU-ID>@psu.edu 

# User specific aliases and functions

## modules
module load python/2.7

## anaconda
export PATH=/storage/work/<YOUR-PSU-ID>/anaconda2/bin:$PATH
export CFLAGS=-I/storage/work/<YOUR-PSU-ID>/anaconda2/lib/python2.7/site-packages/numpy/core/include

## spfeas
export PATH=/storage/home/<YOUR-PSU-ID>/.local/bin/:$PATH

# by default, the job starts in your home directory
cd directory/ #change it to where you put your pbs file, usually pu it next to code to use

# Body of code (include here scripts to run)

   # Call the scripts to run HERE

# Finish up
echo " "
echo "Job Ended at `date`"
echo " "
```
What the header means:
- `#PBS -l nodes=1:ppn=8`sets the number of nodes, and the number of parallel processes. It is uncommon to use more that one node as it requires more advanced coding skills. If you were to send a very demanding job you could make nodes communicate but they don't share the same RAM, so it would be more difficult.

- `#PBS -l walltime=48:00:00` sets the maximum time your job is set to run for. Note this is wall time and not cpu time.

- `#PBS -l pmem=32gb` allocates processor memory.

- `#PBS -j oe` combines output and errors into one stream (in the pbs output file)

- `#PBS -A open` sets the queue you're submitting the job to. You can change it to the economics department queue `i04_a_g_sc_default`.

- `#PBS -m ea` activates mail notifications. Additional options: `b` send at beginning of job, `e` send when a job ends, `a` when job is aborted, `f` when job is terminated with an error.  

- `#PBS -M <psuid>@psu.edu` sets the email to send notifications to.

---
2. In your ACI session, go to folder containing .pbs file, then type `qsub file.pbs`
* To see the status of submitted job type `qstat`
* To cancel job type `qdel job_id`, you can learn the job_id by typing `qstat`