#RHEA

To get started - load existing anaconda and then create a full `anaconda` env in this path

```
module load python/3.7.0-anaconda3-2018.12
conda create --prefix /ccs/proj/lgt100/c51/software/conda_rhea_py3.7 python=3.7 anaconda
```

Then, modify the `.bash_profile` to pick up this anaconda on Rhea and/or Summit
```
if [[ $HOSTNAME == *"rhea"* ]]; then
    echo "HOSTNAME_RHEA = $HOSTNAME"
    module load emacs/25.1
    source /sw/rhea/python/3.7/anaconda3/2018.12/etc/profile.d/conda.sh
    conda activate conda_rhea_py3.7
    export PYTHONUSERBASE=/ccs/proj/lgt100/c51/software/conda_rhea_py3.7
    export PYTHONPATH="$PYTHONUSERBASE/lib/python3.7/site-packages:$PYTHONPATH"
    export PATH="$PYTHONUSERBASE/bin:$PATH"
elif [[ $HOSTNAME == *"login"* ]]; then
    echo "HOSTNAME = $HOSTNAME"
    source /sw/summit/python/3.7/anaconda3/5.3.0/etc/profile.d/conda.sh
    conda activate conda_py3.7
    export PYTHONUSERBASE=/ccs/proj/lgt100/c51/software/conda_py3.7
    export PYTHONPATH="$PYTHONUSERBASE/lib/python3.7/site-packages:$PYTHONPATH"
    export PATH="$PYTHONUSERBASE/bin:$PATH"
fi
```

Now, install `nucleon_elastic_FF`
```
cd /ccs/proj/lgt100/c51/x_files/project_2/production/nucleon_elastic_FF
pip install --user -e .
```
Now
```
cd ../espressodb
pip install -e .
cd ../lattedb
```
make sure `db-config.yaml` is OK then
```
pip install -e .
```
we get an error so we need to install `psycopg2`
```
conda install psycopg2
```
Install `tzlocal`
```
conda install tzlocal
```
We also need to install the hpss module Evan wrote to put files to tape
```
cd /ccs/proj/lgt100/c51/software/src/hpss
pip install -e .
```
