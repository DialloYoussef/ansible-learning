# ansible-learning

Parcours d'apprentissage Ansible, construit **from scratch**, module par module, en exécutant réellement chaque commande. Même méthode que le repo compagnon [`terraform-learning`](https://github.com/DialloYoussef/terraform-learning) : pédagogie étape par étape, exécution réelle systématique, README détaillé par module écrit pour un débutant complet.

## Environnement de ce parcours

- **Poste de contrôle Ansible** : une VM Ubuntu 22.04 (`youssouf-virtual-machine`, IP locale `192.168.92.129`), hébergée sur un ESXi lui-même virtualisé dans VMware Workstation sur la machine Windows physique. Ansible ne tourne pas nativement sur Windows — cette VM en fait office.
- **Ce repo est cloné à la fois sur Windows et sur la VM** (deux working directories du même dépôt GitHub) — le travail réel (écriture de fichiers, exécution des commandes `ansible`) se fait **sur la VM**, où Ansible est installé.
- **Machines cibles** (à partir de la Partie 2 du parcours) : des conteneurs Docker créés **directement sur cette VM** (Docker y fonctionne, contrairement à Docker Desktop sur la machine Windows physique — désactivé indirectement par la désactivation de Hyper-V nécessaire à la virtualisation imbriquée ESXi).

## Parcours

Détail complet : [`ROADMAP.md`](ROADMAP.md) — **12/12, parcours terminé**.

| Dossier | Sujet |
|---|---|
| [`01-bases/`](01-bases/README.md) | Modèle agentless/push-based, commandes ad-hoc, inventaire (`ansible.cfg`, `group_vars`/`host_vars`, patterns de ciblage), premier playbook, idempotence |
| [`02-conteneurs/`](02-conteneurs/README.md) | Conteneurs Docker comme cibles SSH réelles (`Dockerfile`, clé dédiée), connexion Ansible en SSH, plays multiples et `--limit` |
| [`03-playbooks-avances/`](03-playbooks-avances/README.md) | Facts, `when:`, `loop:`, templates Jinja2, handlers/`notify`, secrets avec `ansible-vault` |
| [`04-bonnes-pratiques/`](04-bonnes-pratiques/README.md) | Roles (`ansible-galaxy init`), projet de synthèse Nginx sur plusieurs hôtes, `.gitignore`/`--check`/tags |

Chaque dossier de module a son propre `README.md`, écrit une fois le module terminé — vocabulaire expliqué, chaque commande décortiquée, erreurs réellement rencontrées documentées.

## Pour continuer ce parcours dans une nouvelle session

Voir [`CLAUDE.md`](CLAUDE.md) — contexte et méthodologie à suivre pour poursuivre l'enseignement de façon cohérente avec ce qui a déjà été fait.
