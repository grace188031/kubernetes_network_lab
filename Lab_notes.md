Phase 0 - setup the accounts and VMs


1. Like what I did previously when planning K8s cluster for dell servers, I will check the CPU cores, memory available, storage and GPU. I also check the NIC speed, but for this scneariom I will skip that since this is a Virtual simulation.


- CPU Cores:  14 Cores and 20 Logical Processors - 13th Gen Intel(R) Core(TM) i9-13900H   
- Memory: 64GB
- Storage: C - Free: 1250 GB
- NIC

```
Name                               InterfaceDescription                       Status       LinkSpeed
----                               --------------------                       ------       ---------
Wi-Fi                              Intel(R) Wi-Fi 6E AX211 160MHz             Up           1.4 Gbps
VMware Network Adapter VMnet8      VMware Virtual Ethernet Adapter for VMnet8 Up           100 Mbps
Bluetooth Network Connection       Bluetooth Device (Personal Area Network)   Disconnected 3 Mbps
VMware Network Adapter VMnet1      VMware Virtual Ethernet Adapter for VMnet1 Up           100 Mbps
```

- GPU

```
-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 555.97                 Driver Version: 555.97         CUDA Version: 12.5     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                  Driver-Model | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 4090 ...  WDDM  |   00000000:01:00.0 Off |                  N/A |
| N/A   48C    P8              3W /   99W |       0MiB /  16376MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A      3028    C+G   C:\Program Files (x86)\Steam\steam.exe      N/A      |
+-----------------------------------------------------------------------------------------+
```

1. Prepare the VMWare Workstation Pro.
2. Setup WSL then restart.

```
C:\Users\gzra_>wsl --install
Downloading: Ubuntu
Installing: Ubuntu
Distribution successfully installed. It can be launched via 'wsl.exe -d Ubuntu'
```
```
PS C:\Users\gzra_> wsl --update
Checking for updates.
Updating Windows Subsystem for Linux to version: 3.0.5.
PS C:\Users\gzra_>
PS C:\Users\gzra_> wsl -l -v
  NAME              STATE           VERSION
  docker-desktop    Stopped           2
* Ubuntu-24.04      Stopped           2
  Ubuntu            Stopped           2
PS C:\Users\gzra_> wsl --shutdown

PS C:\Users\gzra_> wsl

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

```
```
grace@AZ2856:~$ sudo apt update && sudo apt full-upgrade -y
[sudo] password for grace:
Get:1 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Hit:2 http://archive.ubuntu.com/ubuntu noble InRelease
Get:3 http://archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Get:4 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1312
```

```
grace@AZ2856:~$ sudo apt install -y git curl jq python3-pip python3-venv pipx openssh-client
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
git is already the newest version (1:2.43.0-1ubuntu7.5).
git set to manually installed.
curl is already the newest version (8.5.0-2ubuntu10.16).
curl set to manually installed.
openssh-client is already the newest version (1:9.6p1-3ubuntu13.20).
openssh-client set to manually installed.
The following packages were automatically installed and are no longer required:
  libdrm-nouveau2 libdrm-radeon1 libgl1-amber-dri libglapi-amber libllvm19 libwayland-server0 libxcb-dri2-0
Use 'sudo apt autoremove' to remove them.
```

```
grace@AZ2856:/mnt/c/Users/gzra_$ pipx ensurepath
Success! Added /home/grace/.local/bin to the PATH environment variable.

Consider adding shell completions for pipx. Run 'pipx completions' for instructions.

You will need to open a new terminal or re-login for the PATH changes to take effect.

Otherwise pipx is ready to go! ✨ 🌟 ✨
```


```
grace@AZ2856:/mnt/c/Users/gzra_$ pipx install --include-deps ansible
  installed package ansible 14.7.0, installed using Python 3.12.3
  These apps are now globally available
    - ansible
    - ansible-community
    - ansible-config
    - ansible-console
    - ansible-doc
    - ansible-galaxy
    - ansible-inventory
    - ansible-playbook
    - ansible-pull
    - ansible-test
    - ansible-vault
    - cffi-gen-src
done! ✨ 🌟 ✨
```

```
grace@AZ2856:~$ ansible --version
/home/grace/.local/share/pipx/venvs/ansible/lib/python3.12/site-packages/ansible/_internal/_ssh/_ssh_agent.py:18: CryptographyDeprecationWarning: DSA is deprecated and support will be removed in a future release. Use a more modern signature algorithm.
  from cryptography.hazmat.primitives.asymmetric.dsa import (
ansible [core 2.21.7]
  config file = None
  configured module search path = ['/home/grace/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/grace/.local/share/pipx/venvs/ansible/lib/python3.12/site-packages/ansible
  ansible collection location = /home/grace/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/grace/.local/bin/ansible
  python version = 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] (/home/grace/.local/share/pipx/venvs/ansible/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.5 (with libyaml v0.2.6)
grace@AZ2856:~$
```

3. Installation of kubectl: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

```
grace@AZ2856:~$  curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 59.0M  100 59.0M    0     0  56.5M      0  0:00:01  0:00:01 --:--:-- 56.5M
grace@AZ2856:~$ curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    64  100    64    0     0    987      0 --:--:-- --:--:-- --:--:--  1000
grace@AZ2856:~$ ls
kubectl  kubectl.sha256
grace@AZ2856:~$ echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
kubectl: OK
grace@AZ2856:~$ sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
grace@AZ2856:~$ kubectl version --client
Client Version: v1.37.4
Kustomize Version: v5.8.1
grace@AZ2856:~$ kubectl version --client --output=yaml
clientVersion:
  buildDate: "2026-12-08T22:12:35Z"
  compiler: gc
  gitCommit: f1f5c455cad34a306c94bf844cc68f5feb1ee861
  gitTreeState: clean
  gitVersion: v1.37.4
  goVersion: go1.26.11
  major: "1"
  minor: "37"
  platform: linux/amd64
kustomizeVersion: v5.8.1
```

4. Install Terraform: https://developer.hashicorp.com/terraform/install

```
grace@AZ2856:~$ wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
--2026-12-15 20:43:33--  https://apt.releases.hashicorp.com/gpg
Resolving apt.releases.hashicorp.com (apt.releases.hashicorp.com)... 3.175.64.116, 3.175.64.97, 3.175.64.90, ...
Connecting to apt.releases.hashicorp.com (apt.releases.hashicorp.com)|3.175.64.116|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1725 (1.7K) [application/x-www-form-urlencoded]
Saving to: ‘STDOUT’

-                                   100%[================================================================>]   1.68K  --.-KB/s    in 0s

2026-12-15 20:43:34 (244 MB/s) - written to stdout [1725/1725]

deb [arch=amd64 signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main
Get:1 https://apt.releases.hashicorp.com noble InRelease [12.8 kB]
Get:2 https://apt.releases.hashicorp.com noble/main amd64 Packages [339 kB]
Hit:3 http://security.ubuntu.com/ubuntu noble-security InRelease
Hit:4 http://archive.ubuntu.com/ubuntu noble InRelease
Hit:5 http://archive.ubuntu.com/ubuntu noble-updates InRelease
Hit:6 http://archive.ubuntu.com/ubuntu noble-backports InRelease
Fetched 352 kB in 1s (548 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
All packages are up to date.
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libdrm-nouveau2 libdrm-radeon1 libgl1-amber-dri libglapi-amber libllvm19 libwayland-server0 libxcb-dri2-0
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  terraform
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 37.7 MB of archives.
After this operation, 130 MB of additional disk space will be used.
Get:1 https://apt.releases.hashicorp.com noble/main amd64 terraform amd64 1.17.3-1 [37.7 MB]
Fetched 37.7 MB in 1s (49.1 MB/s)
Selecting previously unselected package terraform.
(Reading database ... 48195 files and directories currently installed.)
Preparing to unpack .../terraform_1.17.3-1_amd64.deb ...
Unpacking terraform (1.17.3-1) ...
Setting up terraform (1.17.3-1) ...
grace@AZ2856:~$
grace@AZ2856:~$ terraform --version
Terraform v1.17.3
on linux_amd64
```

