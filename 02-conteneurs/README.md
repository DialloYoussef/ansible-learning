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

## Commandes de référence

```bash
docker build -t ansible-target .
docker run -d --name web1 -p 2222:22 ansible-target
docker run -d --name db1  -p 2223:22 ansible-target
docker ps
docker exec -it web1 passwd root
ssh root@localhost -p 2222
```
