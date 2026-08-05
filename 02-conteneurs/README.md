# 02-conteneurs — Préparer des conteneurs Docker comme cibles SSH

Ce module couvre le point 4 de la [`ROADMAP`](../ROADMAP.md) : construire de fausses "machines distantes" avec Docker, atteignables en SSH depuis cette VM, pour remplacer `localhost` comme cible dans les modules suivants. **Ce module ne connecte pas encore Ansible** — seulement une vérification manuelle en SSH. La vraie connexion Ansible (clé dédiée, `ansible_host`/`ansible_user`/`ansible_port`) est le Module 5.

## Pourquoi Docker ici

`localhost` avec `ansible_connection=local` (Modules 2-3) fait exécuter Ansible directement sur cette VM, sans réseau ni SSH. Une vraie utilisation d'Ansible gère des machines **distantes** via SSH. Sans serveurs réels sous la main, des conteneurs Docker, chacun avec un serveur SSH actif, servent de cibles — du point de vue d'Ansible (et de SSH), ce sont des machines comme les autres.

## Le `Dockerfile`

Fichier [`Dockerfile`](Dockerfile) :

```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y openssh-server \
    && mkdir -p /var/run/sshd

RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
```

- `FROM ubuntu:22.04` : image de base, cohérente avec l'OS de la VM. Une image Ubuntu de base **n'a pas** de serveur SSH par défaut.
- `apt-get install -y openssh-server` + `mkdir -p /var/run/sshd` : installe SSH ; le dossier est requis par `sshd` pour démarrer, absent par défaut.
- `sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/'` : autorise la connexion root en SSH (simplification volontaire pour ce lab — à bannir en prod).
- `EXPOSE 22` : documente le port utilisé par le conteneur, n'ouvre rien tout seul (ce sera `docker run -p` qui fait le vrai mapping).
- `CMD ["/usr/sbin/sshd", "-D"]` : démarre `sshd` au premier plan (`-D`) — sans ça, le conteneur s'arrêterait immédiatement (Docker arrête un conteneur dès que son processus principal se termine, or `sshd` sans `-D` se détache en arrière-plan et rend la main).

**Volontairement absent** : aucun mot de passe n'est écrit dans ce fichier (ni ailleurs dans le repo) — réflexe sécurité tenu depuis le début du parcours, un mot de passe est fixé à la main après coup, jamais dans un fichier versionné.

## Construire l'image et lancer les conteneurs

```bash
cd 02-conteneurs
docker build -t ansible-target .

docker run -d --name web1 -p 2222:22 ansible-target
docker run -d --name db1  -p 2223:22 ansible-target

docker exec -it web1 passwd root
docker exec -it db1  passwd root
```

- `docker build -t ansible-target .` : construit l'image à partir du `Dockerfile` du répertoire courant (`.`), l'étiquette (`-t`) `ansible-target`.
- `docker run -d --name <nom> -p <port_vm>:22 ansible-target` : lance un conteneur en arrière-plan (`-d`), nommé (`--name`, alias cohérent avec les hôtes `web1`/`db1` de l'inventaire), avec le port 22 du conteneur mappé sur un port différent de la VM (`2222`/`2223` — pas `22`, déjà pris par le SSH de la VM elle-même).
- `docker exec -it <nom> passwd root` : fixe le mot de passe root **à l'intérieur** du conteneur déjà démarré, en mode interactif (`-it`) — jamais écrit dans un fichier. `docker exec` agit sur un conteneur existant, contrairement à `docker run` qui en crée un nouveau.

## Vérification manuelle (sans Ansible)

```bash
ssh root@localhost -p 2222   # web1
ssh root@localhost -p 2223   # db1
```

Confirmé : connexion réussie sur les deux, `hostname` et `/etc/os-release` une fois connecté prouvent qu'on est bien **dans le conteneur**, pas resté sur la VM.

### Poignée de main SSH, décortiquée

- `The authenticity of host ... can't be established` : première connexion à cet hôte — chaque machine SSH a sa propre paire de clés d'hôte (générée pendant `docker build`, visible dans les logs de build : `Creating SSH2 ED25519 key...`). SSH ne peut pas encore vérifier l'identité d'un hôte qu'il n'a jamais rencontré. C'est le modèle *TOFU* (Trust On First Use).
- Répondre `yes` accepte explicitement la clé présentée.
- `Permanently added ... to the list of known hosts` : la clé publique de l'hôte est mise en cache dans `~/.ssh/known_hosts` sur la VM — les connexions suivantes au même hôte ne redemanderont plus confirmation, **sauf si la clé change** (auquel cas SSH refuse la connexion avec un avertissement bloquant, par sécurité contre une éventuelle usurpation).

### Particularité réelle rencontrée : clé d'hôte partagée entre `web1` et `db1`

En connectant `db1`, SSH a signalé `This host key is known by the following other names/addresses` — **`web1` et `db1` ont exactement la même clé d'hôte** (même fingerprint). Cause : la clé SSH d'un hôte est générée **une seule fois, pendant `docker build`**, puis gravée dans l'image — pas régénérée à chaque `docker run`. Comme les deux conteneurs viennent de la **même image**, ils héritent de la même identité SSH.

Sans conséquence pour ce lab (Ansible et SSH continuent de fonctionner normalement), mais **mauvaise pratique en prod** : deux machines avec la même clé d'hôte ne sont plus distinguables de façon fiable, ce qui défait l'intérêt de la vérification d'hôte SSH. Corrigible en régénérant les clés au démarrage de chaque conteneur (script d'entrée dédié) — non fait ici, limitation connue et assumée, sans impact sur la suite du parcours.

## Commandes de référence — préparation des conteneurs

```bash
docker build -t ansible-target .
docker run -d --name web1 -p 2222:22 ansible-target
docker run -d --name db1  -p 2223:22 ansible-target
docker ps
docker exec -it web1 passwd root
ssh root@localhost -p 2222
```

## 5. Connexion SSH réelle depuis Ansible

Le mot de passe manuel (ci-dessus) a servi à vérifier que SSH fonctionne. Ansible, lui, se connecte avec une **clé dédiée**, pas un mot de passe.

### Clé SSH dédiée

```bash
ssh-keygen -t ed25519 -f id_rsa -N ""
```

Clé séparée de la clé perso de l'utilisateur — isolée, révocable sans impacter ses autres accès. `id_rsa`/`id_rsa.pub` déjà couverts par `.gitignore` (`id_rsa*` ignoré, `!id_rsa.pub` autorisé) : seule la clé **publique** peut finir versionnée.

Injection de la clé publique dans chaque conteneur (pas de mot de passe écrit nulle part) :
```bash
docker exec web1 mkdir -p /root/.ssh
cat id_rsa.pub | docker exec -i web1 sh -c 'cat >> /root/.ssh/authorized_keys'
docker exec web1 chmod 700 /root/.ssh
docker exec web1 chmod 600 /root/.ssh/authorized_keys
# idem pour db1
```

Vérifié : `ssh -i id_rsa root@localhost -p 2222` connecte sans demander de mot de passe.

### Inventaire : `ansible_host`, `ansible_port`, `ansible_user`, `ansible_ssh_private_key_file`

Fichier [`inventory.ini`](inventory.ini) :

```ini
[webservers]
web1 ansible_host=127.0.0.1 ansible_port=2222

[dbservers]
db1 ansible_host=127.0.0.1 ansible_port=2223

[all:vars]
ansible_user=root
ansible_ssh_private_key_file=./id_rsa
```

- `ansible_host` : adresse réelle à contacter — `web1`/`db1` ne sont que des alias internes à Ansible, pas résolus sur le réseau.
- `ansible_port` : port SSH non standard (nos mappings Docker `2222`/`2223`).
- `ansible_ssh_private_key_file` : quelle clé privée utiliser.
- Pas de `ansible_connection` cette fois : **SSH est le mode par défaut**. On avait dû forcer `ansible_connection=local` en Module 2 précisément pour en sortir.

### `ansible.cfg` : `host_key_checking`

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
```

Désactive la vérification de clé d'hôte SSH. Sans ça, Ansible bloquerait dès qu'une clé d'hôte change (rebuild d'image, cf. piège du Module 4) — le mode non-interactif ne peut pas répondre `yes` à une question de confirmation. **Acceptable seulement pour un lab jetable** ; sur de vrais serveurs, désactiver cette vérification ouvre la porte à une attaque de l'homme du milieu.

Vérifié : `ansible all -m ping` → `SUCCESS`/`pong` sur `web1` et `db1`, en SSH réel.

### Rejouer le playbook du Module 3 sur ces vraies cibles

`playbook.yml` (copié depuis `01-bases/`) a tourné sans modification — même comportement qu'en local (idempotence des tâches `file`/`copy`/`command`+`creates` identique).

**Erreur réelle rencontrée** : la tâche `copy` utilisant `{{ message }}` a échoué (`'message' is undefined`). Rappel du Module 2 : les variables (`host_vars`/`group_vars`) sont liées à l'**inventaire**, pas au playbook — copier `playbook.yml` seul, sans le `host_vars/web1.yml` qui l'accompagnait dans `01-bases/`, laisse `message` non définie. Corrigé en créant un `host_vars/web1.yml` propre à cet inventaire.

## Commandes de référence — connexion SSH Ansible

```bash
ssh-keygen -t ed25519 -f id_rsa -N ""
ssh -i id_rsa root@localhost -p 2222
ansible all -m ping
ansible-playbook playbook.yml
```

## 6. Groupes multiples, exécution ciblée

Un playbook est une **liste de plays**, chacune avec son propre `hosts:`. Ajouté à `playbook.yml` :

```yaml
- name: Ping dbservers
  hosts: dbservers
  tasks:
    - name: Afficher un message depuis db1
      ansible.builtin.debug:
        msg: "Bonjour depuis {{ inventory_hostname }}"
```

Vérifié : `ansible-playbook playbook.yml` exécute la 1ère play sur `webservers` (`web1`) puis la 2e sur `dbservers` (`db1`), dans l'ordre du fichier. `{{ inventory_hostname }}` : variable spéciale, toujours égale au nom de l'hôte courant — pas besoin de la définir.

### `--limit`

```
ansible-playbook playbook.yml --limit web1
```

Restreint l'exécution à un sous-ensemble de l'inventaire **au moment du lancement**, sans toucher au `hosts:` des plays. Vérifié : la 1ère play (cible `webservers`, qui contient `web1`) s'exécute normalement ; la 2e (cible `dbservers`, qui ne contient que `db1`, exclu par `--limit web1`) est **sautée proprement** (`skipping: no hosts matched`), sans faire échouer le reste du playbook.

`--limit` accepte les mêmes patterns que les commandes ad-hoc (Module 2) : `--limit 'web*'`, `--limit 'all:!dbservers'`, etc.

## Commandes de référence — groupes et ciblage

```bash
ansible-playbook playbook.yml                 # toutes les plays, tous les hôtes
ansible-playbook playbook.yml --limit web1     # restreint à un hôte/groupe/pattern
```
