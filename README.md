# DOCUMENTATION COMPLÈTE - TP ANSIBLE BY ICHOU Abdelali

## Table des matières
1. [Problèmes SSH et Authentification](#problemes-ssh)
2. [Configuration Vagrant et Réseau](#configuration-vagrant)
3. [Objectif 1 : LAMP](#objectif-1-lamp)
4. [Objectif 2 : MicroK8s](#objectif-2-microk8s)
5. [Tâche Bonus : gepaplexx.microk8s (ÉCHEC)](#tache-bonus)
6. [Commandes Complètes](#commandes-completes)

---

# <a name="problemes-ssh"></a>1. Problèmes SSH et Authentification

## Problème 1.1 : Permission denied (publickey)

### Symptôme
```bash
vagrant@192.168.56.141: Permission denied (publickey).
```

### Cause
Vagrant utilise des clés SSH par défaut, pas des mots de passe. L'authentification par clé n'était pas correctement configurée.

### Solution qui a fonctionné

**Étape 1 : Identifier les clés Vagrant**
```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/vagrant/virtualbox
vagrant ssh-config
```

**Résultat important :**
```
IdentityFile /home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.ed25519
IdentityFile /home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa
```

**Étape 2 : Utiliser la clé RSA (celle qui a fonctionné)**
```bash
# Dans hosts
[webservers]
lamp_server ansible_host=127.0.0.1 ansible_port=2222 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa
```

**⚠️ Note importante :** La clé `vagrant.key.ed25519` ne fonctionnait pas, seule `vagrant.key.rsa` a fonctionné.

---

## Problème 1.2 : Port forwarding vs IP privée

### Symptôme
Confusion entre utiliser `127.0.0.1:2222` ou `192.168.56.141`

### Explication
Vagrant configure **deux méthodes d'accès** :
- **Port forwarding** : `127.0.0.1:2222` (slave-1) et `127.0.0.1:2200` (slave-2)
- **Réseau privé** : `192.168.56.141` (slave-1) et `192.168.56.142` (slave-2)

### Solution finale
**Pour Ansible : utiliser le réseau privé (plus simple)**
```bash
[webservers]
192.168.56.141 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa
```

**Pour accéder aux applications web : utiliser aussi le réseau privé**
```bash
curl http://192.168.56.141/info.php
```

---

## Problème 1.3 : Host key verification failed

### Symptôme
```bash
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

### Cause
Les VMs ont été détruites et recréées, donc les clés SSH ont changé.

### Solution
```bash
# Supprimer les anciennes clés
ssh-keygen -f '/home/abdelali/.ssh/known_hosts' -R '192.168.56.141'
ssh-keygen -f '/home/abdelali/.ssh/known_hosts' -R '192.168.56.142'

# Ou plus radical
rm ~/.ssh/known_hosts

# Puis dans ansible.cfg
[ssh_connection]
ssh_args = -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
```

---

# <a name="configuration-vagrant"></a>2. Configuration Vagrant et Réseau

## Architecture réseau

```
Machine hôte (Ubuntu)
    ↓
VirtualBox
    ↓
    ├─ slave-1 (192.168.56.141)
    │   ├─ NAT : 10.0.2.15 (accès internet)
    │   └─ Private Network : 192.168.56.141 (accès local)
    │
    └─ slave-2 (192.168.56.142)
        ├─ NAT : 10.0.2.15 (accès internet)
        └─ Private Network : 192.168.56.142 (accès local)
```

## Vagrantfile utilisé

```ruby
# Dans vagrant/virtualbox/Vagrantfile
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"  # Ubuntu 22.04

  config.vm.define "slave-1" do |node|
    node.vm.hostname = "slave-1"
    node.vm.network "private_network", ip: "192.168.56.141"
  end

  config.vm.define "slave-2" do |node|
    node.vm.hostname = "slave-2"
    node.vm.network "private_network", ip: "192.168.56.142"
  end
end
```

## Commandes Vagrant essentielles

```bash
# Démarrer les VMs
vagrant up
```
![Screenshot](./Documenation%20screenshoots/vagrant_up.png)

```bash
# Voir le statut
vagrant status
```
![Screenshot](./Documenation%20screenshoots/vagrant_status.png)

```bash
# SSH dans une VM
vagrant ssh slave-1
```
![Screenshot](./Documenation%20screenshoots/vagrant_slave1.png)

```bash
vagrant ssh slave-2
```
![Screenshot](./Documenation%20screenshoots/vagrant_slave2.png)

```bash
# Détruire et recréer
vagrant destroy -f
vagrant up

# Voir la config SSH
vagrant ssh-config
```

---

# <a name="objectif-1-lamp"></a>3. Objectif 1 : Déploiement LAMP

## 3.1 DEMO 1 : lamp_ubuntu2204_onehost

### Configuration finale

**hosts**
```ini
[webservers]
192.168.56.141 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

**ansible.cfg**
```ini
[defaults]
host_key_checking = False
timeout = 30
inventory = hosts

[privilege_escalation]
become = True

[ssh_connection]
ssh_args = -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
```

### Commandes de déploiement

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/lamp_ubuntu2204_onehost

# Test connexion
ansible all -m ping
```
![Screenshot](./Documenation%20screenshoots/onehost_ping.png)

```bash
# Déploiement
ansible-playbook playbook.yml
```
![Screenshot](./Documenation%20screenshoots/onehost_playbook.png)

```bash
# Test application
curl http://192.168.56.141/info.php
firefox http://192.168.56.141/info.php
```

---

## 3.2 DEMO 2 : lamp_ubuntu2204_2hosts_withroles

### Configuration finale

**hosts**
```ini
[webservers]
192.168.56.141 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa

[dbservers]
192.168.56.142 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### Architecture des rôles

```
roles/
├── common/          # Tâches communes (NTP, firewall)
│   ├── tasks/
│   │   └── main.yml
│   ├── handlers/
│   │   └── main.yml
│   └── templates/
│       └── ntp.conf.j2
├── web/             # Serveur web (Apache, PHP)
│   ├── tasks/
│   │   ├── main.yml
│   │   ├── install_httpd.yml
│   │   └── copy_code.yml
│   ├── handlers/
│   │   └── main.yml
│   └── templates/
│       └── index.php.j2
└── db/              # Serveur base de données (MySQL)
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    └── templates/
        └── my.cnf.j2
```

### Commandes de déploiement

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/lamp_ubuntu2204_2hosts_withroles

# Test connexion
ansible all -m ping
```
![Screenshot](./Documenation%20screenshoots/twohost_ping.png)

```bash
# Déploiement
ansible-playbook site.yml -i hosts
```
![Screenshot](./Documenation%20screenshoots/twohost_playbook.png)

```bash
# Test application
curl http://192.168.56.141/index.php
firefox http://192.168.56.141/index.php
```
![Screenshot](Documenation%20screenshoots/twohost_success.png)


### Vérifications de séparation web/db

```bash
# Vérifier slave-1 (web uniquement)
vagrant ssh slave-1
sudo systemctl status apache2  # ✅ Doit tourner
systemctl status mysql         # ❌ Doit être absent
exit

# Vérifier slave-2 (db uniquement)
vagrant ssh slave-2
sudo systemctl status mysql    # ✅ Doit tourner
systemctl status apache2       # ❌ Doit être absent
sudo mysql -u root -ppassword -e "SHOW DATABASES;"
exit
```

---

# <a name="objectif-2-microk8s"></a>4. Objectif 2 : Déploiement Cluster MicroK8s

## 4.1 Architecture du cluster

```
┌─────────────────────────────────────────┐
│          Machine Hôte (Ubuntu)          │
│              Ansible Control            │
└────────────────────┬────────────────────┘
                     │
            ┌────────┴────────┐
            │                 │
            ▼                 ▼
    ┌───────────────┐  ┌───────────────┐
    │   slave-1     │  │   slave-2     │
    │ 192.168.56.141│  │192.168.56.142 │
    │               │  │               │
    │ Control Node  │  │ Worker Node   │
    │  MicroK8s     │──│  MicroK8s     │
    │               │  │               │
    │ ├─ API Server │  │               │
    │ ├─ Scheduler  │  │               │
    │ └─ Controller │  │               │
    └───────────────┘  └───────────────┘
```

## 4.2 Structure du projet

```bash
mkdir -p microk8s_cluster/{roles/{control_node,worker_node}/{tasks,handlers},group_vars,files}

microk8s_cluster/
├── ansible.cfg
├── hosts
├── site.yml                    # Déploiement cluster
├── deploy_nginx.yml            # Déploiement Nginx
├── group_vars/
│   ├── all
│   ├── control_nodes
│   └── worker_nodes
├── roles/
│   ├── control_node/
│   │   └── tasks/
│   │       └── main.yml
│   └── worker_node/
│       └── tasks/
│           └── main.yml
└── files/
    └── nginx-deployment.yaml
```

## 4.3 Configuration complète

### ansible.cfg
```ini
[defaults]
host_key_checking = False
timeout = 60
inventory = hosts
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo

[ssh_connection]
ssh_args = -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
pipelining = True
```

### hosts
```ini
[control_nodes]
control ansible_host=192.168.56.141 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa

[worker_nodes]
worker ansible_host=192.168.56.142 ansible_user=vagrant ansible_ssh_private_key_file=/home/abdelali/.vagrant.d/insecure_private_keys/vagrant.key.rsa

[microk8s_cluster:children]
control_nodes
worker_nodes

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### group_vars/all
```yaml
---
# MicroK8s version
microk8s_channel: "1.28/stable"

# User to run microk8s
microk8s_user: "vagrant"

# Addons to enable on control node
microk8s_addons:
  - dns
  - hostpath-storage
```

### group_vars/control_nodes
```yaml
---
node_type: "control"
```

### group_vars/worker_nodes
```yaml
---
node_type: "worker"
```

## 4.4 Rôle Control Node

**roles/control_node/tasks/main.yml**
```yaml
---
- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600

- name: Install required packages
  apt:
    name:
      - snapd
      - snap
    state: present

- name: Ensure snapd is running
  systemd:
    name: snapd
    state: started
    enabled: yes

- name: Install MicroK8s via snap
  snap:
    name: microk8s
    classic: yes
    channel: "{{ microk8s_channel }}"
  register: microk8s_install

- name: Add user to microk8s group
  user:
    name: "{{ microk8s_user }}"
    groups: microk8s
    append: yes

- name: Wait for MicroK8s to be ready
  shell: microk8s status --wait-ready
  changed_when: false
  retries: 10
  delay: 10
  register: microk8s_status

- name: Enable MicroK8s addons
  shell: "microk8s enable {{ item }}"
  loop: "{{ microk8s_addons }}"
  register: addon_result
  changed_when: "'Enabling' in addon_result.stdout"

- name: Create .kube directory for vagrant user
  file:
    path: /home/{{ microk8s_user }}/.kube
    state: directory
    owner: "{{ microk8s_user }}"
    group: "{{ microk8s_user }}"
    mode: '0755'

- name: Generate kubeconfig
  shell: microk8s config > /home/{{ microk8s_user }}/.kube/config
  args:
    creates: /home/{{ microk8s_user }}/.kube/config

- name: Set kubeconfig ownership
  file:
    path: /home/{{ microk8s_user }}/.kube/config
    owner: "{{ microk8s_user }}"
    group: "{{ microk8s_user }}"
    mode: '0600'

- name: Create kubectl alias
  lineinfile:
    path: /home/{{ microk8s_user }}/.bashrc
    line: "alias kubectl='microk8s kubectl'"
    create: yes

- name: Generate join token for worker nodes
  shell: microk8s add-node --token-ttl 3600 | grep "microk8s join" | head -1
  register: join_command
  changed_when: false

- name: Save join command
  set_fact:
    microk8s_join_command: "{{ join_command.stdout }}"

- name: Display join command
  debug:
    msg: "Worker nodes should run: {{ microk8s_join_command }}"
```

## 4.5 Rôle Worker Node

**roles/worker_node/tasks/main.yml**
```yaml
---
- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600

- name: Install required packages
  apt:
    name:
      - snapd
      - snap
    state: present

- name: Ensure snapd is running
  systemd:
    name: snapd
    state: started
    enabled: yes

- name: Install MicroK8s via snap
  snap:
    name: microk8s
    classic: yes
    channel: "{{ microk8s_channel }}"

- name: Add user to microk8s group
  user:
    name: "{{ microk8s_user }}"
    groups: microk8s
    append: yes

- name: Wait for MicroK8s to be ready
  shell: microk8s status --wait-ready
  changed_when: false
  retries: 10
  delay: 10

- name: Check if already joined cluster
  shell: microk8s kubectl get nodes
  register: cluster_status
  failed_when: false
  changed_when: false

- name: Join the MicroK8s cluster
  shell: "{{ hostvars[groups['control_nodes'][0]]['microk8s_join_command'] }}"
  when: cluster_status.rc != 0
  register: join_result

- name: Wait for node to join cluster
  pause:
    seconds: 30
  when: join_result.changed
```

## 4.6 Playbook principal

**site.yml**
```yaml
---
- name: Deploy MicroK8s Control Node
  hosts: control_nodes
  become: true
  roles:
    - control_node

- name: Deploy MicroK8s Worker Node
  hosts: worker_nodes
  become: true
  roles:
    - worker_node

- name: Verify cluster status
  hosts: control_nodes
  become: true
  tasks:
    - name: Wait for cluster to stabilize
      pause:
        seconds: 30

    - name: Get cluster nodes
      shell: microk8s kubectl get nodes
      register: nodes_output
      changed_when: false

    - name: Display cluster nodes
      debug:
        msg: "{{ nodes_output.stdout_lines }}"
```

## 4.7 Déploiement Nginx

**files/nginx-deployment.yaml**
```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

**deploy_nginx.yml**
```yaml
---
- name: Deploy Nginx to MicroK8s cluster
  hosts: control_nodes
  become: true
  tasks:
    - name: Install pip3
      apt:
        name: python3-pip
        state: present
        update_cache: yes

    - name: Install kubernetes Python module
      pip:
        name: kubernetes
        state: present

    - name: Copy nginx deployment manifest
      copy:
        src: files/nginx-deployment.yaml
        dest: /tmp/nginx-deployment.yaml

    - name: Apply nginx deployment
      shell: microk8s kubectl apply -f /tmp/nginx-deployment.yaml
      register: deploy_result

    - name: Display deployment result
      debug:
        msg: "{{ deploy_result.stdout_lines }}"

    - name: Wait for nginx pods to be ready
      shell: microk8s kubectl wait --for=condition=ready pod -l app=nginx --timeout=300s
      register: wait_result
      retries: 5
      delay: 10

    - name: Get pods status
      shell: microk8s kubectl get pods -l app=nginx
      register: pods_status
      changed_when: false

    - name: Display pods status
      debug:
        msg: "{{ pods_status.stdout_lines }}"

    - name: Get service information
      shell: microk8s kubectl get svc nginx-service
      register: svc_info
      changed_when: false

    - name: Display service information
      debug:
        msg: "{{ svc_info.stdout_lines }}"
```

## 4.8 Commandes de déploiement

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/microk8s_cluster

# Test connexion
ansible all -m ping
```
![Screenshot](./Documenation%20screenshoots/nginx_ping.png)

```bash
# Déployer le cluster (durée : 10-15 min)
ansible-playbook site.yml
```
![Screenshot](./Documenation%20screenshoots/nginx_site_playbook.png)

```bash
# Déployer Nginx
ansible-playbook deploy_nginx.yml
```
![Screenshot](./Documenation%20screenshoots/nginx_deploy.png)

```bash
# Tester
curl http://192.168.56.141:30080
firefox http://192.168.56.141:30080
```
![Screenshot](./Documenation%20screenshoots/nginx_test.png)


## 4.9 Vérifications

```bash
# Se connecter au control node
vagrant ssh slave-1

# Voir les nodes
microk8s kubectl get nodes
# Résultat attendu : 2 nodes (slave-1 et slave-2) Ready

# Voir les pods
microk8s kubectl get pods
# Résultat attendu : 2 pods nginx Running

# Voir les services
microk8s kubectl get svc
# Résultat attendu : nginx-service NodePort 30080

# Voir tous les pods (système inclus)
microk8s kubectl get pods --all-namespaces

# Détails d'un pod
microk8s kubectl describe pod <pod-name>

# Logs d'un pod
microk8s kubectl logs <pod-name>

exit
```
![Screenshot](./Documenation%20screenshoots/nginx_pods_test.png)


---

# <a name="tache-bonus"></a>5. Tâche Bonus : gepaplexx.microk8s (ÉCHEC)

## 5.1 Tentative d'installation

```bash
ansible-galaxy collection install gepaplexx.microk8s
```

## 5.2 Erreur rencontrée

```
ERROR! Failed to resolve the requested dependencies map. 
Could not satisfy the following requirements:
* gepaplexx.microk8s:* (direct request)

Hint: Pre-releases hosted on Galaxy or Automation Hub are not installed 
by default unless a specific version is requested. To enable pre-releases 
globally, use --pre
```

## 5.3 Analyse du problème

**Vérification sur Ansible Galaxy :**
- URL : https://galaxy.ansible.com/gepaplexx/microk8s
- Statut : Collection existe mais problème de téléchargement

**Vérification sur GitHub :**
- Repository : https://github.com/gepaplexx/ansible-collection-microk8s
- **Problème identifié : Le fichier ZIP de release a été supprimé par les auteurs**
- Les releases GitHub ne contiennent plus les artefacts téléchargeables

![Screenshot](./Documenation%20screenshoots/bonus.png)
![Screenshot](./Documenation%20screenshoots/gepaplexx_repo.png)

## 5.4 Tentatives de contournement (toutes échouées)

**Tentative 1 : Installation avec --pre**
```bash
ansible-galaxy collection install gepaplexx.microk8s --pre
```
**❌ Résultat : Même erreur**

**Tentative 2 : Installation depuis une version spécifique**
```bash
ansible-galaxy collection install gepaplexx.microk8s:1.0.0
```
**❌ Résultat : Version non trouvée**

**Tentative 3 : Installation depuis GitHub**
```bash
ansible-galaxy collection install git+https://github.com/gepaplexx/ansible-collection-microk8s.git
```
**❌ Résultat : Échec, artefacts manquants**

## 5.5 Conclusion

**La tâche bonus ne peut pas être réalisée** car :
1. Les auteurs ont supprimé les fichiers ZIP de release du repository GitHub
2. Ansible Galaxy ne peut plus télécharger la collection
3. Aucune alternative de téléchargement n'existe

**Solution alternative :** La version manuelle avec des roles personnalisés (déjà réalisée dans l'Objectif 2) est **fonctionnelle et recommandée**.

---

# <a name="commandes-completes"></a>6. Commandes Complètes - Récapitulatif

## 6.1 Setup initial

```bash
# Installation des outils
sudo apt update
sudo apt install -y ansible vagrant virtualbox

# Vérification
ansible --version
vagrant --version
vboxmanage --version
```

## 6.2 Démarrage des VMs

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/vagrant/virtualbox

# Démarrer
vagrant up

# Vérifier
vagrant status

# Voir config SSH
vagrant ssh-config

# SSH manuel
vagrant ssh slave-1
vagrant ssh slave-2
```

## 6.3 LAMP - Demo 1 (onehost)

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/lamp_ubuntu2204_onehost

# Créer ansible.cfg
cat > ansible.cfg 

# Créer hosts
cat > hosts

# Vérifier/créer vars/default.yml
cat > vars/default.yml

# Test
ansible all -m ping

# Déploiement
ansible-playbook playbook.yml

# Test application
curl http://192.168.56.141/info.php
```

## 6.4 LAMP - Demo 2 (2hosts with roles)

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/lamp_ubuntu2204_2hosts_withroles

# Créer ansible.cfg
cat > ansible.cfg << 'EOF'
...
EOF

# Créer hosts
cat > hosts

# Créer group_vars/all
cat > group_vars/all

# Créer group_vars/webservers
cat > group_vars/webservers

# Test
ansible all -m ping

# Déploiement
ansible-playbook site.yml -i hosts

# Test application
curl http://192.168.56.141/index.php
```

## 6.5 MicroK8s Cluster

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali

# Créer structure
mkdir -p microk8s_cluster/{roles/{control_node,worker_node}/{tasks,handlers},group_vars,files}
cd microk8s_cluster

# Voir section 5 pour le contenu complet

# Test
ansible all -m ping

# Déployer cluster
ansible-playbook site.yml

# Déployer Nginx
ansible-playbook deploy_nginx.yml

# Test
curl http://192.168.56.141:30080
```

## 6.6 Destroy & Recreate

```bash
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/vagrant/virtualbox

# Détruire
vagrant destroy -f

# Recréer
vagrant up

# Re-déployer (exemple avec LAMP 2hosts)
cd ~/Desktop/rennesStudies/TLC/TPS/tp-2-ichou-abdelali/lamp_ubuntu2204_2hosts_withroles
ansible-playbook site.yml -i hosts
```

---

## 📊 Checklist finale

- [x] VMs Vagrant fonctionnelles
- [x] Authentification SSH par clés
- [x] LAMP Demo 1 (onehost) déployé
- [x] LAMP Demo 2 (twohost) déployé
- [x] Cluster MicroK8s déployé (2 nodes)
- [x] Nginx déployé sur Kubernetes
- [x] Documentation complète
- [x] Projet sur GitLab
- [ ] Tâche bonus (impossible)

---

**Date de réalisation :** 2026-02-05  
**Plateforme :** Ubuntu 24.04 LTS  
**Vagrant :** 2.4.x  
**Ansible :** 2.17.x  
**MicroK8s :** 1.28/stable