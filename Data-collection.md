Collecting the data is a multi-step process.
* [mres](#mres)
* [spec](#spec)
* [spec_4D](#spec_4D)
* [formfac](#formfac)
* [formfac_4D](#formfac_4D)


### mres
Lassen example:
```
cd /usr/workspace/coldqcd/c51/x_files/project_2/production/a12m310_a
python ../nucleon_elastic_FF/scripts/get_res_phi.py 300 5560 5
python ../nucleon_elastic_FF/scripts/avg_mres.py 300 5560 5
```
Individual data files from each config get placed here by the `get` script
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/a12m310_a_cfg.h5```
The `avg` script then places the src averaged and concatenated file here
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/avg/a12m310_a_avg.h5```


### spec
Lassen example:
```
cd /usr/workspace/coldqcd/c51/x_files/project_2/production/a12m310_a
python ../nucleon_elastic_FF/scripts/get_spec.py 300 5560 5
python ../nucleon_elastic_FF/scripts/avg_spec.py 300 5560 5
```
Individual data files from each config get placed here by the `get` script
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/a12m310_a_cfg.h5```
The `avg` script then places the src averaged and concatenated file here
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/avg/a12m310_a_avg.h5```

### spec_4D
Lassen example:
```
cd /p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a
for no in $(seq 300 5 5560); do nucelff spec_4D/$no -s -t 0.5; done
for no in $(seq 300 5 5560); do nucelff spec_4D_tslice/$no --average-spec; done
cd /usr/workspace/coldqcd/c51/x_files/project_2/production/a12m310_a
python ../nucleon_elastic_FF/scripts/concatenate_spec_4D_tslice.py 300 5560 5
```
NOTE - we will be adding command line options to nucelff so that this can be driven by python such that a src list can be provided, so that the averaging will only happen over specified srcs, and also make a unique name for the average file.


### formfac
Lassen example
```
cd /usr/workspace/coldqcd/c51/x_files/project_2/production/a12m310_a
python ../nucleon_elastic_FF/scripts/get_formfac.py 300 5560 5
python ../nucleon_elastic_FF/scripts/avg_formfac.py 300 5560 5
```
These routines only collect the `charges` or zero-momentum current insertion results.  Individual data files from each config get placed here by the `get` script
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/a12m310_a_cfg.h5```
The `avg` script then places the src averaged and concatenated file here
```/p/gpfs1/walkloud/c51/x_files/project_2/production/a12m310_a/data/avg/a12m310_a_avg.h5```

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