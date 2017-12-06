This document includes instructions on starting a Dask cluster running XArray and Jupyter on Google Cloud Platform.  It uses Kubernetes and Helm to manage configuration, though no experience with these tools should be necessary.

## Start a Kubernetes cluster on Google

### Using the Web interface

1.  Navigate to [cloud.google.com](https://cloud.google.com)
2.  Navigate to the [Console](https://console.cloud.google.com) by clicking on the "Console" button in the upper right
3.  Select the `pangeo` billing project in the upper left, just to the right of the title text "Google Cloud Platform"
4.  Navigate to [Kubernetes Engine](https://console.cloud.google.com/kubernetes) on the left panel under "Compute"
5.  Press the "Create Cluster" button
6.  Enter settings for your cluster.  Here is where you specify how many machines you want and of what size.  To start out we'll use five virtual machines with four CPUs each
    1.  Under "Machine type" select the "4 vCPUs" option
    2.  Under "Size" enter the number 5
    3.  Scroll to the bottom of the page and press the "Create" button
7.  Wait a few minutes, Google is finding some computers for you

### Using gcloud

The `gcloud` command line interface is useful if you want to manage Google compute cloud resources from your local machine.  For command line instructions we refer you to the excellent [Zero to JupyterHub](http://zero-to-jupyterhub.readthedocs.io/en/latest/create-k8s-cluster.html#setting-up-kubernetes-on-google-cloud) instructions.

### How to delete this cluster

At some point in the future we will want to release these resources.  You can navigate to the same screen and delete the cluster from here either with the "Delete" option at the top or with the trash can icon that will appear next to the cluster when it is created.


## Connect to the Cluster

Once you see a green check mark next to your cluster you can proceed.

We now need to connect to the cluster with a machine that has the  Kubernetes control program,`kubectl`.  You can either install `kubectl` on your own machine, for which many instructions are available on the web, or you can use the cloud shell.  

In either case, click on your cluster to go to its page, then click the "Connect" option in the top-center.  Either connect using the cloud shell (simplest) or by using `gcloud` to pull the kubernetes connection credentials to your local machine.  In either case you will be prompted to run something like the following gcloud command to get credentials:

    gcloud container clusters get-credentials cluster-1 --zone us-central1-a --project pangeo-181919

From here you can use the `kubectl` command to check on the state of your cluster.  

```
mrocklin@pangeo-181919:~$ kubectl get nodes
NAME                                       STATUS    ROLES     AGE       VERSION
gke-cluster-1-default-pool-aeab4b1b-gggw   Ready     <none>    8m        v1.7.8-gke.0
gke-cluster-1-default-pool-aeab4b1b-hc0v   Ready     <none>    8m        v1.7.8-gke.0
gke-cluster-1-default-pool-aeab4b1b-kbr2   Ready     <none>    8m        v1.7.8-gke.0
gke-cluster-1-default-pool-aeab4b1b-pspj   Ready     <none>    8m        v1.7.8-gke.0
gke-cluster-1-default-pool-aeab4b1b-s3zd   Ready     <none>    8m        v1.7.8-gke.0
```

## Install and configure Helm

Helm will allow us to easily configure more complex Kubernetes deployments. We are stealing these instructions from the excellent [Zero to JupyterHub Instructions](http://zero-to-jupyterhub.readthedocs.io/en/latest/setup-helm.html).  You need to do both of the steps below:

1.  Install on your machine (or the cloud shell)

    This need to be done once per machine on which you use helm:

        curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get | bash

2.  Install on the Kubernetes cluster

    This needs to be done for each new cluster you create

    ```
    kubectl --namespace kube-system create sa tiller
    kubectl create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller
    helm init --service-account tiller
    ```

### Add Dask helm repository

We maintain dask-specific helm charts in https://github.com/dask/helm-chart .  You can add this as a helm repository as follows

```
helm repo add dask https://dask.github.io/helm-chart
helm repo update
```

## Install dask on your cluster

The following command sets up a dask-scheduler, several dask-workers, and a Jupyter server on your Kubernetes cluster

    helm install dask/dask

These might take a minute to deploy, you can check on their status with `kubectl`

    kubectl get pods
    kubectl get services

```
mrocklin@pangeo-181919:~$ kubectl get pods
NAME                                  READY     STATUS              RESTARTS   AGE
bald-eel-jupyter-924045334-twtxd      0/1       ContainerCreating   0          1m
bald-eel-scheduler-3074430035-cn1dt   1/1       Running             0          1m
bald-eel-worker-3032746726-202jt      1/1       Running             0          1m
bald-eel-worker-3032746726-b8nqq      1/1       Running             0          1m
bald-eel-worker-3032746726-d0chx      0/1       ContainerCreating   0          1m
```

```
mrocklin@pangeo-181919:~$ kubectl get services
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)                       AGE
bald-eel-jupyter     LoadBalancer   10.11.247.201   35.226.183.149   80:30173/TCP                  2m
bald-eel-scheduler   LoadBalancer   10.11.245.241   35.202.201.129   8786:31166/TCP,80:31626/TCP   2m
kubernetes           ClusterIP      10.11.240.1     <none>           443/TCP                       48m
```

You can use the addresses under `EXTERNAL-IP` to connect to your now-running Jupyter and Dask systems.

Notice the name `bald-eel`.  This is the name that Helm has given to your particular deployment of Dask.  You could, for example, have multiple Dask-and-Jupyter clusters running at once and each would be given a different name.  You will use this name to refer to your deployment in the future.  You can list all active helm deployments with 

    helm list

```
NAME            REVISION        UPDATED                         STATUS          CHART           NAMESPACE
bald-eel        1               Wed Dec  6 11:19:54 2017        DEPLOYED        dask-0.1.0      default
```

## Connect to Dask and Helm

When we ran `kubectl get services` we saw some externally visible IPs

```
mrocklin@pangeo-181919:~$ kubectl get services
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)                       AGE
bald-eel-jupyter     LoadBalancer   10.11.247.201   35.226.183.149   80:30173/TCP                  2m
bald-eel-scheduler   LoadBalancer   10.11.245.241   35.202.201.129   8786:31166/TCP,80:31626/TCP   2m
kubernetes           ClusterIP      10.11.240.1     <none>           443/TCP                       48m
```

We can navigate to these from any web browser.  One is the Dask diagnostic dashboard.  The other is the Jupyter server.  You can log into the Jupyter notebook server with the password, `dask`.

Create a notebook in Jupyter and connect to your Dask cluster with the following lines

```python
from dask.distributed import Client, config
client = Client(config['scheduler-address'])
client
```

## Configure containers

By default the deployment above launched three workers using one core each and a standard conda environment.  We will want to customize our configuration a bit to change the number and size of workers, and the software installed on the workers and the Jupyter server.  Copy the following yaml into a config.yaml file on your machine where you ran Helm.

```yaml
worker:
  replicas: 8
  limits:
    cpu: 2
    memory: 7500000000
  pipPackages: >-
    git+https://github.com/gcsfs/gcsfs.git
    git+https://github.com/xarray/xarray.git
  condaPackages: >-
    -c conda-forge 
    zarr
    blosc

# We want to keep the same packages on the worker and jupyter environments
jupyter:
  pipPackages: >-
    git+https://github.com/gcsfs/gcsfs.git
    git+https://github.com/xarray/xarray.git
  condaPackages: >-
    -c conda-forge 
    zarr
    blosc
```

This config file overrides configuration for number and size of workers and the conda and pip packages installed on the worker and Jupyter containers.  In general we will want to make sure that these two software environments match.

Update your deployment to use this configuration file.  Note that *you will not use helm install* for this stage.   That would create a *new* deployment on the same Kubernetes cluster.  Instead you will upgrade your existing deployment by using the current name

    helm upgrade bald-eel dask/dask -f config.yaml

This will update those containers that need to be updated.  It may take a minute or so.

As a reminder, you can list the names of deployments you have using `helm list`

## Check status and logs

For standard issues you should be able to see worker status and logs using the Dask dashboard (in particular see the worker links from the `info/` page).  However if your workers aren't starting you can check on the status of pods and their logs with the following commands

```
kubectl get pods
kubectl logs <PODNAME>
```

```
mrocklin@pangeo-181919:~$ kubectl get pods
NAME                                  READY     STATUS    RESTARTS   AGE
bald-eel-jupyter-3805078281-n1qk2     1/1       Running   0          18m
bald-eel-scheduler-3074430035-cn1dt   1/1       Running   0          58m
bald-eel-worker-1931881914-1q09p      1/1       Running   0          18m
bald-eel-worker-1931881914-856mm      1/1       Running   0          18m
bald-eel-worker-1931881914-9lgzb      1/1       Running   0          18m
bald-eel-worker-1931881914-bdn2c      1/1       Running   0          16m
bald-eel-worker-1931881914-jq70m      1/1       Running   0          17m
bald-eel-worker-1931881914-qsgj7      1/1       Running   0          18m
bald-eel-worker-1931881914-s2phd      1/1       Running   0          17m
bald-eel-worker-1931881914-srmmg      1/1       Running   0          17m

mrocklin@pangeo-181919:~$ kubectl logs bald-eel-worker-1931881914-856mm
EXTRA_CONDA_PACKAGES environment variable found.  Installing.
Fetching package metadata ...........
Solving package specifications: .
Package plan for installation in environment /opt/conda/envs/dask:
The following NEW packages will be INSTALLED:
    fasteners: 0.14.1-py36_2 conda-forge
    monotonic: 1.3-py36_0    conda-forge
    zarr:      2.1.4-py36_0  conda-forge
Proceed ([y]/n)?
monotonic-1.3- 100% |###############################| Time: 0:00:00  11.16 MB/s
fasteners-0.14 100% |###############################| Time: 0:00:00 576.56 kB/s
...
```

## Delete Helm deployment

You can always delete a helm deployment using its name

    helm delete bald-eel

Note that this does not destroy the cluster you have allocated on Google.  It merely cleans up the current containers that you have built so far.  You are still being billed.  You can delete the cluster through the cloud.google.com interface