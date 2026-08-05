# 04-bonnes-pratiques — Roles

Module 10 de la [`ROADMAP`](../ROADMAP.md), début de la Partie 4. Réutilise les conteneurs `web1`/`db1`, clé SSH via `../02-conteneurs/id_rsa`.

## Pourquoi un role

Jusqu'ici, tout s'empilait dans un seul `playbook.yml` qui grossissait à chaque module. Un **role** est une structure de dossiers standardisée, reconnue automatiquement par Ansible, qui range chaque type de contenu à un endroit fixe — réutilisable d'un projet à l'autre, partageable (Ansible Galaxy).

```bash
ansible-galaxy init motd
```
génère le squelette. Contenu créé :
- `tasks/main.yml` : liste de tâches du role (équivalent du `tasks:` d'une play).
- `handlers/main.yml` : handlers propres au role.
- `defaults/main.yml` : variables par défaut — précédence la **plus basse**, pensées pour être écrasées par qui utilise le role.
- `vars/main.yml` : variables internes — précédence plus haute, pas pensées pour être modifiées de l'extérieur.
- `meta/main.yml` : métadonnées (dépendances vers d'autres roles...).
- `templates/` : **pas généré par défaut**, à créer soi-même si le role utilise `template`.
- `tests/`, `README.md` : ignorés ici.

Plus besoin de déclarer `templates:`/`handlers:` explicitement dans une tâche — la structure de dossiers **est** la déclaration, Ansible sait où chercher (`src: motd.j2` suffit, sans chemin, si le fichier est dans `templates/`).

## Contenu du role `motd`

Repris du Module 8 (`template` + `handler`/`notify`), déplacé dans la structure standard :

[`motd/tasks/main.yml`](motd/tasks/main.yml) :
```yaml
---
- name: Déployer un message d'accueil via template
  ansible.builtin.template:
    src: motd.j2
    dest: /etc/motd
  notify: Confirmer le déploiement
```

[`motd/handlers/main.yml`](motd/handlers/main.yml) :
```yaml
---
- name: Confirmer le déploiement
  ansible.builtin.debug:
    msg: "motd mis à jour, handler déclenché"
```

**Erreur réelle rencontrée** : premier collage avec **deux marqueurs `---`** dans chaque fichier (celui du squelette généré + celui collé par-dessus) — deux documents YAML dans un seul fichier, qu'Ansible ne sait pas charger comme une liste de tâches unique. Corrigé en ne gardant qu'un seul `---` en tête de fichier.

## Utiliser le role dans un playbook

[`playbook.yml`](playbook.yml) :
```yaml
- name: Utiliser le role motd
  hosts: webservers
  roles:
    - motd
```

`roles:` remplace `tasks:` — Ansible exécute automatiquement tout le contenu de `motd/tasks/main.yml`. Vérifié : `ansible-playbook playbook.yml` exécute la tâche du role, affichée avec le préfixe `[motd : ...]` (Ansible indique de quel role vient chaque tâche dans la sortie).

## Module 11 — Projet de synthèse : Nginx via un role

Même méthode que `motd`, appliquée à un vrai service système, sur **deux** hôtes (`web1` et `db1`).

### Nouveaux modules, tous deux déclaratifs (idempotents nativement, comme `file`)

[`nginx/tasks/main.yml`](nginx/tasks/main.yml) :
```yaml
- name: Installer nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: yes

- name: Démarrer et activer nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes

- name: Déployer la page d'accueil
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
  notify: Redémarrer nginx
```

- `apt` : équivalent Ansible de `apt install`. `state: present` = installé, peu importe l'état de départ. `update_cache: yes` = `apt update` avant, pour éviter un cache périmé.
- `service` : équivalent de `systemctl start`/`enable`. `state: started` = démarré s'il ne l'est pas déjà. `enabled: yes` = démarrage automatique au boot.
- `template` : identique au Module 8, réutilisé pour la page HTML.

[`nginx/handlers/main.yml`](nginx/handlers/main.yml) :
```yaml
- name: Redémarrer nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
```
`state: restarted` (pas `started`) : un handler ne se déclenche que sur un vrai changement, donc on veut **forcer** le redémarrage à ce moment précis — `started` n'aurait rien fait si le service tournait déjà.

### Playbook ciblant deux groupes

[`playbook-nginx.yml`](playbook-nginx.yml) :
```yaml
- name: Installer et configurer Nginx via un role
  hosts: webservers:dbservers
  roles:
    - nginx
```
`webservers:dbservers` : union de deux groupes (Module 2), pour cibler `web1` **et** `db1` en une seule play.

### Résultat

1er run : 4 tâches `changed` sur les deux hôtes (install, start, template, handler déclenché). Détail réel : `[WARNING]: auto-installing missing dependency: python3-apt` — bibliothèque requise par le module `apt`, absente de l'image minimale, installée automatiquement.

Runs suivants : tout `ok`, `changed=0`, handler absent — idempotence confirmée.

Vérification que nginx sert vraiment le contenu (pas de port 80 exposé vers la VM, donc test **depuis l'intérieur** du conteneur via Ansible) :
```
ansible webservers:dbservers -m ansible.builtin.uri -a "url=http://localhost/ return_content=yes"
```
`200 OK` sur les deux, avec le contenu rendu **différemment par hôte** (`Bienvenue sur web1` / `Bienvenue sur db1`) — le template s'est bien adapté à chaque cible.

## Module 12 — Bonnes pratiques : `.gitignore`, `--check`, tags

Dernier module de la roadmap. Trois points.

### `.gitignore` adapté à Ansible

En place depuis le début du parcours (fichier racine) : clés SSH générées (`id_rsa*`, sauf `id_rsa.pub`), mots de passe de vault en clair (`.vault_pass`, `vault_pass.txt`), fichiers `.retry` (générés automatiquement après un échec, pour ne rejouer que les hôtes en échec), logs. Audit : rien à ajouter pour ce projet.

Nuance à connaître pour un projet plus gros : des **roles téléchargés** (`ansible-galaxy install -r requirements.yml`) se gitignorent — reproductibles depuis `requirements.yml`, pas du code écrit par soi. Nos roles (`motd`, `nginx`) sont écrits par nous : ils restent committés.

### `--check` — récap consolidé

Déjà vu en détail (Module 3 : simulation sans application réelle ; Module 7 : `command`/`shell` non supportés, tâche sautée plutôt que simulée). Réflexe pro : toujours `--check --diff` avant un vrai run sur une cible qui compte, en gardant en tête que ça ne couvre pas les modules `command`/`shell`.

### Tags

Un `tags:` sur une tâche permet de n'exécuter qu'un sous-ensemble d'un playbook, à la demande — utile sur un gros playbook où on ne veut pas toujours tout rejouer.

```yaml
- name: Installer nginx
  ansible.builtin.apt: ...
  tags: install

- name: Démarrer et activer nginx
  ansible.builtin.service: ...
  tags: service

- name: Déployer la page d'accueil
  ansible.builtin.template: ...
  tags: config
```

```bash
ansible-playbook playbook-nginx.yml --tags config        # seulement les tâches taguées "config"
ansible-playbook playbook-nginx.yml --skip-tags service  # tout sauf "service"
ansible-playbook playbook-nginx.yml --list-tags           # liste les tags, sans rien exécuter
```

Vérifié : `--tags config` exclut totalement les tâches non taguées `config` de l'exécution (pas un `skipping`, elles n'apparaissent même pas — différent d'un `when:` faux). `Gathering Facts` échappe toujours au filtrage par tags.

## Commandes de référence

```bash
ansible-galaxy init <nom_du_role>
ansible-playbook playbook.yml
ansible-playbook playbook-nginx.yml
ansible webservers:dbservers -m ansible.builtin.uri -a "url=http://localhost/ return_content=yes"
ansible-playbook playbook-nginx.yml --tags config
ansible-playbook playbook-nginx.yml --list-tags
```
