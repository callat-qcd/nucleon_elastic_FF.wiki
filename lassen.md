Steps to generate tasks and run jobs on Lassen.

We will use the `a06m220L` ensemble as an example to describe the steps.

Before making any files, or running any jobs make sure both your `~/.bashrc` and `.bash_profile` have 
```
umask u=rwx,g=rwx,o=
```
at the top (`o=rx` is also OK).


1. [area51 file:](#area51-file) Make sure the `nucleon_elastic_FF/scripts/area51_files/a06m220L.py` file is up to date.

2. [mq_valence](#valence-quark-mass) Tune the valence quark mass starting with 1 src / cfg on 20% of the configs.  After making tasks, one needs to [submit jobs](#job-submission) as well as the [emergency shutdown](#shutdown) you can do if someone else's jobs are failing uncontrollably (this happens on the machines sometimes).

3. [spectrum](#spectrum) Run 8 srcs / cfg 


### area51 file
On Lassen, the `nucleon_elastic_FF` repo is located at 
```
/usr/workspace/coldqcd/c51/x_files/project_2/production/nucleon_elastic_FF
```
The area51 files are in the folder `scripts/area51_files`.  The base name is the ensemble name.  Before starting runs, ask Andre to double check your file.  At the top of the file, when tuning, we want to set these four keys:
```
params['tuning_mq']   = True
params['tuning_ms']   = True
params['run_ff']      = False
params['run_strange'] = True
```
Then, we want to go to the production directory to make tasks.  The order of tasks to make is 
```
gradient flow HISQ config
sources
props
spectrum
```
Each task has its own script to generate the xml and METAQ input file.  If things work smoothly, after the submission of the source generator, the tasks should self-submit - but - the user has to pay attention to see what goes wrong, if anything.  When tuning, we start on 20% of the configs, maximally spaced.  The `a06m220L` ensemble was generated saving every 6th MDTU, so when tuning, we want to skip by 30 trajectories.

To make tasks, go to the production directory - for `a06m220L` on lassen, there are 2 streams - picking stream a, 
```
cd /usr/workspace/coldqcd/c51/x_files/project_2/production/a06m220L_a
```
Make sure the flowed configs exist:
```
python ../nucleon_elastic_FF/scripts/METAQ_gflow.py 750 3744 6
```
When the configs exist, make sources
```
python ../nucleon_elastic_FF/scripts/METAQ_src.py 750 3744 30
```
This starts on `cfg=750` and goes to `cfg=3744` with every 30th trajectory: 750, 780, 810, ...
Given sources, we then make propagators
```
python ../nucleon_elastic_FF/scripts/METAQ_prop.py 750 3744 30
```
If you try to make a prop task where a source is missing, the prop task generator will submit the source generation script.  If the setup is working properly, the source task will make the prop task.

### valence quark mass
After running on 100 configs of each stream with a single source per config, we will collect the pion correlation functions and measure the mass, then re-adjust the valence quark mass to match the HISQ-HISQ taste-5 pion mass.  As we progress, we adjust the valence light and strange quark mass in the area51 file, `MV_L` and `MV_S`.

### job submission
Before submitting any jobs, make sure both your `~/.bashrc` and `~/.bash_profile` have 
```
umask u=rwx,g=rwx,o=
```
at the top of the file.  A simple utility to view available nodes, and how many jobs you are running is 
```
lsfjobs -u $USER
```
To view all jobs by us (and LSD), you can run 
```
lsfjobs | grep latticgc
```




For the `a06m220L` ensemble, the jobs use 8 Lassen nodes each.  Therefore, we must submit Lassen jobs in units of 8 nodes.  The simplest thing to do is submit 8-node jobs (for now).  Job submission happens from
```
cd /usr/workspace/coldqcd/c51/x_files/project_2/metaq
```
To submit an 8-node job, one simply executes
```
bsub x/lassen_8n.R.sh
```
Notice, in this script is a set of folders relative to the metaq working dir where the job will look for work, specified by `METAQ_TASK_FOLDERS`.  We should have a few users submit batches of 10 - 40 jobs each and monitor them.  If things work well (no complaints from LC) we can submit jobs with the `lassen_8n.py` script, which you can run in a screen session.  If you use this script, that will auto-submit production jobs, makes sure to add your username:email to the `email` dictionary at the top of the file.


### Shutdown
If you notice someones jobs are "chewing" through tasks without actually successfully launching the jobs, and it is not you (so you can not `bkill <jobid>` the offending job) you can always move all of the remaining tasks from the `todo` and `priority` folder to the `hold` folder.  This will prevent scripts from making new tasks (since they exist in `hold`) and the running job will notice there are no more tasks to do, so it will exit.



### spectrum