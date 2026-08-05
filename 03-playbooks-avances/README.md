# 03-playbooks-avances — Variables, facts, conditions, boucles

Module 7 de la [`ROADMAP`](../ROADMAP.md). Réutilise les conteneurs `web1`/`db1` du Module 4-6 (`../02-conteneurs`), clé SSH partagée via `../02-conteneurs/id_rsa`.

## Facts

`ansible.builtin.setup` collecte des infos sur la cible (OS, IP...), transformées en variables (`ansible_distribution`, `ansible_hostname`...) sans rien définir soi-même.

**Piège rencontré** : les facts ne sont gatherés automatiquement que par la tâche implicite `Gathering Facts`, en tête de **chaque play d'un playbook**. Une commande **ad-hoc** isolée (`ansible ... -m debug`) n'a pas de facts disponibles — chaque commande ad-hoc est indépendante, sans état partagé avec un `setup` lancé juste avant. Les facts ne s'utilisent de façon fiable que dans un playbook.

```bash
ansible web1 -m setup -a "filter=ansible_distribution*"   # explorer les facts (ad-hoc, sans les utiliser)
```
```yaml
- name: Afficher l'OS via les facts
  ansible.builtin.debug:
    msg: "OS : {{ ansible_distribution }} {{ ansible_distribution_version }}"
```

## `when:` — conditions

```yaml
- name: Message si Ubuntu
  ansible.builtin.debug:
    msg: "C'est bien Ubuntu"
  when: ansible_distribution == "Ubuntu"
```

`when:` évalue une expression ; si fausse, la tâche est **sautée** (`skipping`, pas une erreur). Vérifié avec deux tâches en miroir (`== "Ubuntu"` vs `== "Debian"`) : une `ok`, l'autre `skipping`.

## `loop:` — boucles

Sur une liste simple, `{{ item }}` = élément courant :
```yaml
- name: Afficher plusieurs messages
  ansible.builtin.debug:
    msg: "Élément : {{ item }}"
  loop:
    - un
    - deux
    - trois
```
Une tâche, exécutée 3 fois (une par élément), affichée séparément à chaque itération.

Sur une liste de dictionnaires (usage réel courant) : `item.<clé>` accède aux champs.
```yaml
- name: Créer plusieurs fichiers avec du contenu différent
  ansible.builtin.copy:
    content: "{{ item.contenu }}"
    dest: "/root/{{ item.nom }}"
  loop:
    - { nom: "fichier1.txt", contenu: "Premier fichier" }
    - { nom: "fichier2.txt", contenu: "Deuxième fichier" }
```

### Piège rencontré : `playbook_dir` ne veut rien dire pour une tâche distante

Premier essai avec `dest: "{{ playbook_dir }}/{{ item.nom }}"` → échec : `Destination directory ... does not exist`.

`playbook_dir` pointe vers le dossier du fichier `.yml`, sur la **VM (poste de contrôle)**. Mais `dest:` d'un module comme `copy`/`file` désigne toujours un chemin sur la **cible** (`web1`, un conteneur avec son propre système de fichiers). Au Module 3, ça "marchait" uniquement parce que la cible était `localhost` — contrôle et cible étaient la même machine, le chemin existait par coïncidence des deux côtés. Dès que la cible est une vraie machine distante (Module 5+), il faut un chemin qui existe **sur elle** — corrigé en `dest: "/root/{{ item.nom }}"` (connecté en `root`, `/root/` existe forcément).

**Règle à retenir** : dans une tâche qui touche au système de fichiers d'une cible distante, ne jamais utiliser un chemin pensé pour la VM de contrôle.

## Templates Jinja2

`copy` copie un fichier tel quel (on avait triché avec `content: "{{ message }}"` en Module 3 — une seule variable inline). `template` va plus loin : le fichier source (`.j2` par convention) peut contenir variables **et** logique Jinja2 (`{% if %}`, `{% for %}`), rendue avant d'être déposée sur la cible.

[`motd.j2`](motd.j2) :
```jinja2
Bienvenue sur {{ inventory_hostname }} ({{ ansible_distribution }} {{ ansible_distribution_version }})
Généré par Ansible.
```

```yaml
- name: Déployer un message d'accueil via template
  ansible.builtin.template:
    src: motd.j2
    dest: /etc/motd
```

`src:` est résolu par rapport au dossier du playbook (contrairement à `dest:`, un chemin sur la **cible** distante — voir le piège `playbook_dir` plus haut).

**Point rassurant clarifié en pratique** : `dest: /etc/motd` ne touche jamais `/etc/motd` de la VM — `web1` est un conteneur Docker isolé, avec son propre système de fichiers. Même en SSH via `localhost:2222`, on écrit dans le `/etc/motd` du conteneur, pas celui de la VM (vérifié : `cat /etc/motd` sur la VM reste inchangé).

## Handlers + `notify`

Un **handler** est une tâche spéciale, définie dans un bloc `handlers:` séparé de `tasks:` (même niveau de la play), qui ne s'exécute que si une tâche la **notifie** — et seulement si cette tâche a réellement produit `changed: true`.

```yaml
tasks:
  - name: Déployer un message d'accueil via template
    ansible.builtin.template:
      src: motd.j2
      dest: /etc/motd
    notify: Confirmer le déploiement

handlers:
  - name: Confirmer le déploiement
    ansible.builtin.debug:
      msg: "motd mis à jour, handler déclenché"
```

Vérifié sur plusieurs runs : `template` à `changed` → `RUNNING HANDLER [Confirmer le déploiement]` apparaît. `template` à `ok` (rien à changer) → handler totalement absent de la sortie, aucune notification.

**Deux erreurs réelles rencontrées, toutes deux des copier-coller mal placés** :
1. `notify:` ajouté à une **copie** de la tâche collée par erreur à l'intérieur du bloc `handlers:`, au lieu de la vraie tâche dans `tasks:`. La vraie tâche exécutée n'avait aucun `notify:` → rien ne se déclenchait, malgré un `changed: true` bien réel.
2. Après correction partielle, **deux copies** de la tâche `template` sont restées dans `tasks:` — la 1ère (sans `notify:`) appliquait déjà le changement, donc la 2e (avec `notify:`) ne trouvait plus rien à changer (`ok`) et ne notifiait jamais. Résolu en supprimant le doublon, ne gardant qu'une seule tâche portant `notify:`.

**Leçon pratique** : `notify:` doit être sur la tâche qui produit *effectivement* le changement à surveiller — vérifier qu'il n'existe pas de doublon de cette tâche ailleurs dans le playbook qui absorberait le changement en premier.

## `ansible-vault` — gérer un secret sans le committer en clair

Jusqu'ici, la règle de sécurité tenue depuis le début du parcours était "ne jamais écrire de secret dans un fichier" (mots de passe SSH tapés en interactif, clés gitignorées). `ansible-vault` permet d'aller plus loin : **stocker** un secret dans un fichier, tout en le rendant safe à committer, en le chiffrant.

```bash
ansible-vault create secret.yml
```

Demande un mot de passe de vault (à retenir), ouvre un éditeur (`vim` par défaut — mode insertion avec `i`, sauvegarde avec `Échap` puis `:wq`; `export EDITOR=nano` avant la commande pour un éditeur plus simple). Contenu écrit :
```yaml
db_password: "1234"
```

Sur disque, le fichier est illisible :
```
$ANSIBLE_VAULT;1.1;AES256
373164363432313764...
```
En-tête = version du format + algorithme (AES256) ; le reste est le contenu chiffré, en hexadécimal. Vérifier le contenu réel sans le déchiffrer sur disque : `ansible-vault view secret.yml`.

### Utiliser la variable chiffrée dans un playbook

```yaml
- name: Facts
  hosts: webservers
  vars_files:
    - secret.yml
  tasks:
    ...
    - name: Afficher le secret (démo uniquement)
      ansible.builtin.debug:
        msg: "Mot de passe : {{ db_password }}"
```

`vars_files:` charge le fichier comme source de variables, au même titre qu'un `group_vars`/`host_vars` classique — Ansible sait qu'il est chiffré et le déchiffre à la volée, à condition de fournir le mot de passe du vault.

Vérifié : `ansible-playbook playbook.yml` seul → `ERROR! Attempting to decrypt but no vault secrets found`. Avec `--ask-vault-pass` (prompt interactif) → déchiffre et exécute normalement.

### Non-interactif : `--vault-password-file`

`--ask-vault-pass` bloque toute automatisation (CI/CD, cron). Solution : un fichier contenant le mot de passe en clair, **jamais committé** (`.gitignore` racine le couvre déjà : `.vault_pass`/`vault_pass.txt`).

```bash
echo "mot_de_passe_vault" > .vault_pass
chmod 600 .vault_pass
ansible-playbook playbook.yml --vault-password-file .vault_pass
```

Vérifié : `git check-ignore -v .vault_pass` confirme qu'il est bien ignoré, `secret.yml` (chiffré) reste, lui, safe à versionner.

## Commandes de référence

```bash
ansible web1 -m setup -a "filter=ansible_distribution*"
ansible-playbook playbook.yml
ansible-vault view secret.yml
ansible-vault edit secret.yml
ansible-playbook playbook.yml --vault-password-file .vault_pass
```
