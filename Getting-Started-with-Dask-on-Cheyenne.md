This documents how to set up an environment to run XArray on Cheyenne.  In
particular it covers the following:

1.  Install conda and creating an environment
2.  Configure Jupyter
3.  Launch Dask with a job scheduler
4.  Launch a Jupyter server for your job
5.  Connect to Jupyter and the Dask dashboard from your personal computer

This document assumes that you already have an account on Cheyenne, and are
comfortable using the command line.

You should log into Cheyenne now.

Installing a software environment
---------------------------------

After you have logged into Cheyenne, download and install Miniconda:

    wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
    chmod +x Miniconda3-latest-Linux-x86_64.sh
    ./Miniconda3-latest-Linux-x86_64.sh

This contains a self-contained Python environment that we can manipulate safely
without requiring the involvement of IT.  It also allows you to create isolated
software environments so that we can experiment in the future safely.

Create a new conda environment for our pangeo work:

    conda create -n pangeo -c conda-forge \
        python=3.6 dask distributed xarray jupyterlab mpi4py

Activate this environment

    source activate pangeo

Your prompt should now look like this:

    (pangeo) mrocklin@cheyenne5:~>

And if you ask where your Python command lives, it should direct you to
somewhere in your home directory:

    (pangeo) mrocklin@cheyenne5:~> which python
    /glade/u/home/mrocklin/miniconda3/envs/pangeo/bin/python

Install the development version of dask's distributed scheduler.  We need this
for MPI deployment.

    pip install git+https://github.com/mrocklin/distributed.git@cli-logic --upgrade


Configure Jupyter
-----------------

(If you don't plan to use Jupyter notebooks then you can safely skip this
section.)

Jupyter notebook servers include a password for security.  We're going to setup
a password for ourselves.  First we generate the Jupyter config file

    jupyter notebook --generate-config

This created a file in `~/.jupyter/jupyter_notebook_config.py`.  If you open
that file and search for "password", you'll see a line like the following:

    #c.NotebookApp.password = u''

The instructions in the comments of the config file tell you to generate a
hashed password by entering the following commands:

    $ ipython

```python
In [1]: from notebook.auth import passwd; passwd()
Enter password:
```

You can enter a password of your choice, and it will return to you a hashed
password that encodes the same information, but is safe to include in a
publicly accessible config file.  I entered "password" (do not do this) and go
the following output:

```python
Out[1]: 'sha1:69a76df803b9:99ca27341563cd85ba4e78684128e1f4ad2d8d0d'
```

Copy that string into your `jupyter_notebook_config.py` config file

    c.NotebookApp.password = u'sha1:69a76df803b9:99ca27341563cd85ba4e78684128e1f4ad2d8d0d'

Great.  We're done with that.


Launch Dask with a script
-------------------------

Copy and paste the following text into a file, dask.sh:

```bash
#!/bin/bash
#PBS -N sample
#PBS -q regular
#PBS -A UCLB0022
#PBS -l select=2:ncpus=72:mpiprocs=6:ompthreads=6
#PBS -l walltime=01:00:00
#PBS -j oe
#PBS -m abe

# Qsub template for UCAR CHEYENNE
# Scheduler: PBS

# This writes a scheduler.json file into your home directory
# You can then connect with the following Python code
# >>> from dask.distributed import Client
# >>> client = Client(scheduler_file='~/scheduler.json')

rm -f scheduler.json
mpirun --np 12 dask-mpi --nthreads 6 --memory-limit 24e9 --interface ib0
```

This script asks for two nodes with 36 cores each.  It breaks up each node into
6 MPI processes, each of which gets 6 cores and 24GB of RAM each.  You can
tweak the numbers above if you like, but you'll have to match some constraints
in the PBS directives on the top and the `mpirun` keywords on the bottom.

Submit this script to run on the cluster with `qsub`

    qsub dask.sh

And track its progress with `qstat`

    $ qstat -u $USER

	chadmin1:
																Req'd  Req'd   Elap
	Job ID          Username Queue    Jobname    SessID NDS TSK Memory Time  S Time
	--------------- -------- -------- ---------- ------ --- --- ------ ----- - -----
	1681778.chadmin mrocklin regular  sample      27872   2 144    --  00:20 R 00:01

When this job runs it places a `scheduler.json` file in your home directory.
This contains the necessaary information to connect to this cluster from
anywhere in the network.  We'll do that now briefly from the login node.  In
the next section we'll set up a Jupyter notebook server on your allocation.

    $ ipython

```python
from dask.distributed import Client
client = Client(scheduler_file='scheduler.json')
client
```

```python
Out[3]: <Client: scheduler='tcp://10.148.0.92:8786' processes=11 cores=66>
```

Launch and connect to Jupyter
-----------------------------

From your same session on the login node, run the following code:

```python
from dask.distributed import Client
client = Client(scheduler_file='scheduler.json')
client
import socket
host = client.run_on_scheduler(socket.gethostname)

import os
user = os.environ['USER']

def start_jlab(dask_scheduler):
    import subprocess
    proc = subprocess.Popen(['jupyter', 'lab', '--ip', host, '--no-browser'])
    dask_scheduler.jlab_proc = proc

client.run_on_scheduler(start_jlab)

print("ssh -N -L 8787:%s:8787 -L 8888:%s:8888 -l %s cheyenne.ucar.edu" % (host, host, user))
```

This should print out a statement like the following:

	ssh -N -L 8787:r13i2n1:8787 -L 8888:r13i2n1:8888 -l mrocklin cheyenne.ucar.edu

You can run this command from your personal computer (not the terminal logged
into Cheyenne) to set up SSH-tunnels that will allow you to log into web
servers running on your allocation.  Afterwards, you should be able to open the
following links in your web browser on your computer:

-  Jupyter Lab: [http://localhost:8888](http://localhost:8888)
-  Dask dashboard: [http://localhost:8787/status](http://localhost:8787/status)

The SSH tunnels will route these into the correct machine in your cluster allocation.

Open a notebook and perform a simple computation
------------------------------------------------

From the [Jupyter Lab webpage](http://localhost:8888) you can create and manage
work in notebooks.

TODO: create notebook for them to download and run through.

From the [Dask dashboard](http://localhost:8787) you can track the cluster's
progress as you do your work.