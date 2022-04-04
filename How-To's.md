# How-To's
Collected here are walkthroughs, typically explaining how to configure and set up a specific part of the Manulab systems. Some are tutorials/introductions to how and why existing systems work the way they do, while others are troubleshooting guides for when stuff stops working.

## k3s and Ansible
The Raspberry Pi cluster that houses the PrintMan server is built using a version of [Kubernetes (K8S)](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/) called [k3s](https://rancher.com/docs/k3s/latest/en/). K8S is a container orchestration system that provides tools for deploying and managing applications across a large number of connected computers, and is widely used across the IT industry for scalable, distributed software systems.

### The Raspberry Pi Cluster
The Pi's in the cluster (aka "Hagen", or "The Garden") are all running Raspberry Pi OS Lite (64-bit), with k3s. Each Pi is set up identically, with hostnames in the form of 'busk00', 'busk01' etc.

### Ansible
Ansible is a tool for automating administration tasks across a large number of distributed systems. It's used to run scripts and commands on several machines at once, instead of doing it manually one by one. Ansible scripts are called 'playbooks', and collect a set of commands that are to be run on each system. Playbooks use .yaml format. In this project, playbooks are used to automate and simplify the setup of new RPi nodes in the system, both in the server cluster, and for the OctoPrint devices.

###  Tutorial: Setting up a local cluster sandbox
If you want to try out setting up k3s on a cluster that simulates the real RPi cluster, you can do this using VM's.
#### Multipass
Multipass lets you quickly set up a number of lightweight Ubuntu VM's on your system. You can use these as a sandbox for testing out and playing around with k3s and Ansible, without destroying the actual cluster (please don't mess with the RPi cluster unless you know what you're doing...)
1. Download and install [Multipass](https://multipass.run/)
2. Set up a number of VM's. 3-4 is fine for testing, but the real cluster consists of 9 machines.
  - In a bash terminal run `for i in {0..8}; do multipass launch --name busk0$i; done;`. This will start up 9 VM's named 'busk00', 'busk01' etc. 
    - **Warning**: Multipass defaults to assigning 4GB of RAM for each VM. This is also the amount of RAM on the RPi 4B's we use. If your machine can't handle this, use fewer VM's (3-4 at minimum). You can also assign less RAM to each VM, though performance will suffer greatly.
3. To be able to SSH into the VM's, copy the SSH pub-key used by Multipass into your `~/.ssh/` dir. 
  - The key is usually stored in `/var/snap/multipass/common/data/multipassd/ssh-keys/id_rsa`. You will need to sudo this command.
  - Be sure to take ownership of the key you copied with `sudo chown [yourUser]:[yourUserGroup] ~/.ssh/id_rsa`, otherwise the ssh service won't use it (since it's owned by root:root by default)
4. Test that you can ssh in to a VM:
  - Use `multipass list` to see the IP's of your VM's
  - Use `ssh ubuntu@[the VM's IP]`, and type "yes" when asked if you want to connect to the host.
  - If this succeeds, continue.
5. [Set up Ansible on your machine](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-ansible-with-pip) 