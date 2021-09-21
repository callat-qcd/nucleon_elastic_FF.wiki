Steps to generate tasks and run jobs on Lassen.

We will use the `a06m220L` ensemble as an example to describe the steps.

1. [area51 file:](#area51-file) Make sure the `nucleon_elastic_FF/scripts/area51_files/a06m220L.py` file is up to date.

2. [mq_valence](#valence-quark-mass) Tune the valence quark mass starting with 1 src / cfg on 20% of the configs.  After making tasks, one needs to [submit jobs](#job-submission).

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
Each task has its own script to generate the xml and METAQ input file.  If things work smoothly, after the submission of the source generator, the tasks should self-submit - but - the user has to pay attention to see what goes wrong, if anything.



### valence quark mass


### job submission

### spectrum