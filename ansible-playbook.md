# Ansible Installation on Ubuntu 20.04

**Official Documentation:**
[https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html)

## Installation Steps

```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

---

# Kubernetes Cluster Installation Using Ansible Playbooks

## Test Machines Details

### testmachine-1 (Master Node)

* IP Address: `192.168.30.99`
* Username: `syed`
* Password: `devops`

### testmachine-2 (Worker Node)

* IP Address: `192.168.30.100`
* Username: `syed`
* Password: `devops`

---

## Step 1: Configure Passwordless SSH for User `syed`

From the Ansible control node, run the following commands:

```bash
ssh-copy-id syed@192.168.30.99
ssh-copy-id syed@192.168.30.100
```

---

## Step 2: Create Inventory File (`hosts`)

Inside the **user creation** directory, create a file named `hosts`:

```ini
[master]
master1 ansible_host=192.168.30.99 ansible_user=syed

[worker]
worker1 ansible_host=192.168.30.100 ansible_user=syed
```

---

## Step 3: Verify Connectivity

Check whether Ansible can connect to both machines:

```bash
ansible all -i hosts -m ping
```

If the ping is successful, the machines are accessible and ready.

---

## Step 4: Create `kube` User Using Ansible Playbook

Run the user creation playbook:

```bash
ansible-playbook -i hosts user_creation.yml --extra-vars 'ansible_become_pass=devops'
```

This playbook will:

* Create a user named `kube`
* Grant sudo permissions to the `kube` user
* Password for `kube` user will be `devops1`

---

## Step 5: Configure Passwordless SSH for User `kube`

After creating the `kube` user, set up passwordless SSH:

```bash
ssh-copy-id kube@192.168.30.99
ssh-copy-id kube@192.168.30.100
```

---

## Step 6: Create New Inventory File (`hosts2`)

Inside the **ansible** directory, create a new inventory file named `hosts2`:

```ini
[master]
master1 ansible_host=192.168.30.99 ansible_user=kube

[worker]
worker1 ansible_host=192.168.30.100 ansible_user=kube
```

---

## Step 7: Run Kubernetes Playbooks

### Initial Kubernetes Setup (Both Nodes)

```bash
ansible-playbook -i hosts2 initial_kube.yaml --extra-vars 'ansible_become_pass=devops1'
```

---

### Configure Master Node

```bash
ansible-playbook -i hosts2 master.yaml --extra-vars 'ansible_become_pass=devops1'
```

---

### Configure Worker Node

**Important:**
Before running the worker playbook, update the **master node IP address** inside the `worker.yaml` file.

```bash
ansible-playbook -i hosts2 worker.yaml --extra-vars 'ansible_become_pass=devops1'
```


