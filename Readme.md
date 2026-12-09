# Mini-projet Ansible — Déploiement Nginx & Webapp

Automatisation du déploiement d’une application web avec **Ansible** :
1. **Partie 1** — playbook simple (Nginx système + page HTML + jeu)
2. **Partie 2** — rôles Ansible + **Docker** + Nginx en **reverse proxy**

---

## Architecture

```text
                    ┌─────────────────────────────┐
                    │  node1 (contrôleur Ansible) │
                    │  ansible-playbook …         │
                    └──────────────┬──────────────┘
                                   │ SSH
                                   ▼
┌──────────────────────────────────────────────────────────────┐
│                     node2 (cible / prod)                     │
│                                                              │
│   Partie 1 : Nginx système → /usr/share/nginx/html           │
│                                                              │
│   Partie 2 :                                                 │
│     Internet ──► nginx (:80) ──proxy──► webapp1 (:80)        │
│                   Docker                  Docker             │
│                        └──── custom_net ────┘                │
│     Accès direct webapp aussi sur hôte :8082                 │
└──────────────────────────────────────────────────────────────┘
```

| Rôle | Machine | IP lab (exemple) |
|------|---------|------------------|
| Contrôleur Ansible | node1 | `10.0.36.4` |
| Cible `client1` (prod) | node2 | `10.0.36.5` |

---

## Structure du projet

```text
mini-projet-ansible/
├── README.md
├── docs/preuves/                 # Captures de validation
├── app-init/                     # Partie 1 — playbook simple
│   ├── ansible.cfg
│   ├── hosts
│   ├── group_vars/all.yml
│   ├── host_vars/
│   ├── nginx_playbook.yaml
│   ├── templates/
│   ├── files/playbook_stacker.zip
│   └── vars/logos.yaml
└── app-template/                 # Partie 2 — rôles + Docker
    ├── ansible.cfg               # roles_path = .
    ├── hosts
    ├── group_vars/all.yml
    ├── host_vars/
    ├── nginx_webapp_playbook.yaml
    ├── nginx/                    # Rôle reverse proxy Docker
    │   └── tasks/main.yml
    └── webapp/                   # Rôle application conteneurisée
        ├── tasks/main.yml
        ├── defaults/main.yml
        ├── meta/main.yml         # depends on nginx
        ├── templates/
        └── files/playbook_stacker.zip
```

---

## Prérequis

- Ansible ≥ 2.9 sur le contrôleur
- Accès SSH vers la cible (clé ou mot de passe)
- Pour la Partie 2 : Docker + `python-docker-py` sur la cible
- OS cible testé : **CentOS 7** (lab EazyTraining)

---

## Partie 1 — Playbook simple (`app-init`)

### Objectif

Installer Nginx sur la cible, déployer une page Jinja2 et le jeu *playbook stacker*.

### Configuration

Adapter les fichiers :

```yaml
# host_vars/client1.yml
ansible_host: <IP_NODE2>

# group_vars/all.yml
ansible_user: root
ansible_python_interpreter: /usr/bin/python
ansible_ssh_extra_args: '-o StrictHostKeyChecking=no'
```

### Lancer

```bash
cd app-init
ansible prod -m ping
ansible-playbook nginx_playbook.yaml -v
```


### Résultat attendu

```text
PLAY RECAP
client1 : ok=8  changed=…  failed=0
```

```bash
curl -I http://<IP_NODE2>   # HTTP/1.1 200
```

![Lab — installation Ansible](docs/preuves/00-lab-ansible-install.png)

![Partie 1 — validation HTTP](docs/preuves/01-partie1-http.png)

---

## Partie 2 — Rôles + Docker (`app-template`)

### Objectif

- Rôle **nginx** : réseau Docker `custom_net` + conteneur reverse proxy (`:80`)
- Rôle **webapp** : contenu HTML + conteneur `webapp1` derrière le proxy (`:8082` exposé)

### Corrections `<FIX IT>`

| Fichier | Valeur |
|---------|--------|
| `nginx_webapp_playbook.yaml` | `role: webapp` |
| `webapp/meta/main.yml` | `dependencies: [role: nginx]` |
| `group_vars/all.yml` | user SSH + interpréteur Python |
| `host_vars/client*.yml` | IPs des nœuds |
| `ansible.cfg` | `roles_path = .` |
| `webapp/tasks/main.yml` | déploiement conteneur + fichiers |

### Préparer Docker sur la cible

```bash
# Sur node2
yum install -y docker python-docker-py
# Si systemd indisponible (lab) :
dockerd >/var/log/dockerd.log 2>&1 &
docker info
```

Libérer le port 80 (Nginx système de la Partie 1) avant le proxy Docker — déjà géré dans le rôle nginx :

```yaml
- name: Stop host nginx if it occupies port 80
  shell: nginx -s stop || true
```

### Lancer

```bash
cd app-template
ansible prod -m ping
ansible-playbook nginx_webapp_playbook.yaml -v
```

### Résultat attendu

```text
PLAY RECAP
client1 : ok=13  changed=…  failed=0
```

```bash
curl -I http://<IP_NODE2>        # proxy nginx → 200
curl -I http://<IP_NODE2>:8082   # webapp directe → 200
ssh root@<IP_NODE2> "docker ps"
```

![Partie 2 — playbook SUCCESS](docs/preuves/02-partie2-playbook.png)

![Partie 2 — conteneurs Docker](docs/preuves/03-partie2-docker-ps.png)

![Partie 2 — HTTP 200](docs/preuves/04-partie2-http.png)

### Preuves navigateur (pages déployées)

Page servie via le **proxy Nginx** (`:80`) — template Jinja2 + mention `Managed by Ansible` :

![Page Mastering Ansible — proxy :80](docs/preuves/05-page-nginx-proxy-80.png)

Même application exposée directement sur le conteneur webapp (`:8082`) :

![Page Mastering Ansible — webapp :8082](docs/preuves/06-page-webapp-8082.png)

Jeu **Playbook Stacker** déployé avec le playbook :

![Jeu Playbook Stacker](docs/preuves/07-page-playbook-stacker.png)

---

## Concepts Ansible couverts

| Concept | Où |
|---------|-----|
| Inventory (groupes prod/staging) | `hosts` |
| Variables host/group | `host_vars/`, `group_vars/` |
| Playbook + tasks + handlers | `app-init/nginx_playbook.yaml` |
| Templates Jinja2 | `templates/*.j2` |
| Modules `package`, `template`, `unarchive`, `uri` | Partie 1 |
| **Roles** + dépendances | `nginx/`, `webapp/` |
| Docker (`docker_network`, `docker_image`, `docker_container`) | Partie 2 |
| Idempotence | relancer le playbook sans casser l’état |

---

## Auteur

**Alvir** — [github.com/alvirranyadja](https://github.com/alvirranyadja)


