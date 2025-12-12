# Ansible Playbook Demo on Amazon Linux EC2

This project demonstrates installing Ansible on an EC2 instance, creating basic playbooks, and executing them.  
![](./img/overview.png)

### Screenshot: Ping Playbook Output
![Ping Output](./img/output-1.png)

### Screenshot: ping.yml in VS Code
![Ping YAML](./img/ping.png)

---

# 3. Amazon EC2 instance used for Ansible
![EC2 Instance](./img/ec2.png)

---

# 4. Create File Playbook

## Go to playbooks directory
```bash
cd /etc/ansible/playbooks/
```

## Create createfile.yml
```bash
nano createfile.yml
```

Example content:
```yaml
- name: Create a file
  hosts: localhost
  tasks:
    - name: Create a new file
      ansible.builtin.file:
        path: /root/newfile.txt
        state: touch
```

## Run create file playbook
```bash
ap createfile.yml
```

### Screenshot: createfile.yml in VS Code
![Create File YAML](./img/file.png)

### Screenshot: Create File Output
![Create File Output](./img/output-2.png)

---

# Commands 

```bash

# 1. Setup Ansible on EC2

## Install Ansible

sudo yum install ansible


## Set Hostname

sudo hostnamectl hostname ansible
sudo reboot


## Switch to root

sudo -i


## Update system packages

sudo yum update


## Install Ansible again (if required)

sudo yum install ansible


# 2. Ping Playbook

## Navigate to Ansible directory
cd /etc/ansible/

## Create ping.yml
nano ping.yml

Example content:

- name: check connectivity
  hosts: localhost
  tasks:
    - name: check connectivity with ping
      ansible.builtin.ping:

## Reload profile

source /etc/profile

## Run ping playbook
ap ping.yml
```

# Summary

This project covers:

- Installing and configuring Ansible on Amazon Linux  
- Creating and executing ping.yml  
- Creating and executing createfile.yml  
- Understanding basic Ansible modules (ping, file)  
- Running playbooks using ap alias  
