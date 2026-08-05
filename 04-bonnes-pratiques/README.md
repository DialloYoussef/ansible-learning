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

## Commandes de référence

```bash
ansible-galaxy init <nom_du_role>
ansible-playbook playbook.yml
```
