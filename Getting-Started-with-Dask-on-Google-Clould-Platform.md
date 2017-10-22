This documents how to set up an environment to run Xarray and dask on [Google Cloud Platform](https://cloud.google.com/). In particular it covers the following:

1.  Install dask-kubernetes
1.  Launch a dask-kubernetes cluster
1.  Connect to Jupyter and the Dask dashboard from your personal computer

This document assumes that you already have an account and an active project on Google Cloud Platform, and are
comfortable using the command line.

You will need to install the following:

- [gcloud](https://cloud.google.com/sdk/gcloud/) for authentication and
  launching clusters
- [kubectl](https://kubernetes.io/docs/tasks/kubectl/install/) for interacting
  with the kubernetes driver.
- [dask-kubernetes](https://github.com/jhamman/dask-kubernetes) for launching/controlling the dask-kubernetes cluster. *Note: Make sure you checkout the `pangeo` branch.*

Installing a software environment
---------------------------------

From your local machine (not GCP), install `gcloud` and `kubectl` following the directions included in the links above. Then install `dask-kubernetes`:

```
git checkout https://github.com/jhamman/dask-kubernetes.git
cd dask-kubernetes
python setup.py install
```

Launch the dask-kubernetes cluster
----------------------------------

First make sure that the [enable the containers API](https://cloud.google.com/container-engine/docs/quickstart)
on the project. This should already be done for pangeo.

Choose a name for your cluster (e.g. pangeo)

```NAME=pangeo```

create the cluster

```dask-kubernetes create $NAME```

To launch with a provided file:

```
dask-kubernetes create $NAME settings.yaml
```

By default, the process will block until done, and then print details about the created cluster to the screen, including the addresses of the dask-scheduler, the jupyter notebook, and the Bokeh status monitor. This same information can be retrieved again with the info command. Most users will want to navigate to the notebook first, which can also be achieved by calling

```
dask-kubernetes notebook $NAME
```

Additional usage documentation for the `dask-kubernetes` tools can be found in its [readme](https://github.com/jhamman/dask-kubernetes/blob/pangeo/README.md).

When you are done, delete the cluster with the following:

```
dask-kubernetes delete $NAME
```

Connecting to a jupyter notebook
--------------------------------
TODO

Connecting to the dask-scheduler
--------------------------------