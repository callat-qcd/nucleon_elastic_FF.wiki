Collecting the data is a multi-step process.


### mres

### spec

### spec_4D

### formfac

### formfac_4D

step 1: for each src/tsep, tslice data to range [t0,t0+tsep_1]
```
cd /gpfs/alpine/proj-shared/lgt100/c51/x_files/project_2/production/a15m310L_a
for no in $(seq 300 5 5295); do nucelff formfac_4D/$no -s; done
```
step 2: for each cfg, avg all srcs of tslice correlators
```
cd /ccs/proj/lgt100/c51/x_files/project_2/production/a15m310L_a
python ../nucleon_elastic_FF/scripts/avg_formfac_4D_tslice.py 300 5295 5
```
step 3: concatenate all cfgs together for single file
```
python ../nucleon_elastic_FF/scripts/concatenate_formfac_4D_tslice.py 300 5295 5
```