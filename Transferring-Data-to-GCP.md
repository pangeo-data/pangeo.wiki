I wanted to start moving some data into GCP.

I started by creating a new compute-engine instance of type `n1-standard-4` (4 vCPUs, 15 GB memory) in the `us-central1-a` region. I used the `ubuntu-1404-trusty-v20171010` image since I knew the iRODS package was available for this operating system.

## iRODS Commands

I added the following to the startup script (as instructed on the [iRODS packages site](https://packages.irods.org/))
```
wget -qO - https://packages.irods.org/irods-signing-key.asc | sudo apt-key add -
echo "deb [arch=amd64] https://packages.irods.org/apt/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/renci-irods.list
sudo apt-get update
```

Then once the instance booted, I install the icommands:
```
sudo apt-get install -y irods-icommands
```

[This](https://github.com/CyVerse-Ansible/ansible-irods-icommands) would have probably been easier.

## Creating a Persistent Disk

I also created a 10TB persistent disk called `gfdl-cm-2-6` to attach to it. Once the instance booted, I attached it with the command
```
gcloud compute instances attach-disk data-transfer --disk=gfdl-cm2-6
```

Then I formatted it and mounted it based on the [GCP instructions](https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting)
```
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
sudo mkdir -p /mnt/disks/gfdl-cm-2-6
sudo mount -o discard,defaults /dev/sdb /mnt/disks/gfdl-cm-2-6
sudo chmod a+w /mnt/disks/gfdl-cm-2-6
```

## Transferring the data

I followed the [cyverse instructions](https://wiki.cyverse.org/wiki/display/DS/Setting+Up+iCommands) to initialize and start the irods connection. I navigated remotely to the location of the data
```
icd /iplant/home/shared/iclimate
```
Then I navigated locally to the persistent disk
```
cd /mnt/disks/gfdl-cm-2-6
```
And started copying some data
```
igetwild /iplant/home/shared/iclimate/control .ocean.nc e &
```

