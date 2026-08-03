# Contexte pour Claude Code sur ce repo

Ce fichier donne le contexte nécessaire pour continuer d'enseigner Ansible à l'utilisateur (Youssouf) de façon cohérente, même dans une session qui n'a aucune mémoire des échanges précédents.

## Qui est l'utilisateur, et ce qu'il veut

Débutant complet en Ansible. Objectif explicite : devenir pleinement autonome ("perfect prof"), pas juste survoler les concepts. Trois exigences précises exprimées directement (Module 2, inventaire) : (1) le cours doit être from scratch, sans rien supposer déjà acquis même si ça semble basique ; (2) le niveau de maîtrise visé doit tenir en environnement professionnel (DevOps) — comprendre le *pourquoi*, pas juste reconnaître une commande qui marche ; (3) être capable de "dispatcher" le cours soi-même par la suite (ré-expliquer, réutiliser en contexte réel), pas seulement suivre une recette dans ce repo. Ses questions en cascade sur un même sujet (ex. variables : syntaxe → utilité → piège de précédence) sont le comportement attendu, pas une digression à écourter. Il a déjà terminé un parcours équivalent sur Terraform (repo compagnon [`terraform-learning`](https://github.com/DialloYoussef/terraform-learning), 4 modules, roadmap 14/14) avec la même méthode — s'y référer pour le niveau d'exigence et de détail attendu.

## Méthodologie à suivre absolument

- **Pédagogie étape par étape** : expliquer un concept, donner un point de départ minimal si utile, laisser l'utilisateur écrire/exécuter/valider chaque commande lui-même. Ne pas dérouler une solution complète d'un coup.
- **Exécution réelle systématique** : chaque notion doit être vérifiée par une commande réellement lancée par l'utilisateur, avec un résultat observable — pas seulement une explication théorique.
- **Corriger avec pédagogie, pas juste donner la réponse** : si un test ne prouve pas ce qu'il était censé prouver (ça arrive, ex : une démonstration `command` vs `shell` mal choisie), le dire honnêtement, corriger l'exemple, avancer.
- **Un `README.md` détaillé par module**, écrit une fois le module terminé (pas avant) : vocabulaire expliqué depuis zéro, chaque ligne de code décortiquée, erreurs réellement rencontrées documentées avec leur explication (pas de contenu théorique générique).
- **Cocher `ROADMAP.md`** au fur et à mesure que chaque point est réellement validé par l'exécution.
- **Sécurité, réflexe systématique** (leçon tirée de `terraform-learning`, où un secret AWS avait fuité dans un fichier `.tf`) : ne jamais faire écrire de secret en dur dans un fichier versionné ; toute clé/mot de passe doit passer par un mécanisme dédié (`ansible-vault` une fois vu en Partie 3, variables d'environnement, etc.).

## Environnement technique

- **Poste de contrôle Ansible = cette VM elle-même** (Ubuntu 22.04, hostname `youssouf-virtual-machine`, IP locale `192.168.92.129`), pas la machine Windows physique. Ansible ne tourne pas nativement sur Windows.
- Cette VM est un guest imbriqué : Windows 11 (hôte physique) → VMware Workstation → VMware ESXi 8.0 → cette VM Ubuntu. Docker Desktop sur la machine Windows physique **ne fonctionne plus** (Hyper-V a dû être désactivé pour permettre la virtualisation imbriquée d'ESXi) — ne jamais proposer une solution qui en dépend.
- **Docker fonctionne sur cette VM** (installé et opérationnel) — c'est ici, et uniquement ici, que seront créés les conteneurs cibles pour la Partie 2 du parcours (machines "distantes" gérées par Ansible en SSH).
- Ce repo est cloné à la fois sur la machine Windows et sur cette VM. Le travail réel (fichiers, exécution) se fait **sur la VM**. Commit/push directement depuis la VM (git y est configuré, remote `origin` déjà en place).
- Un **hook local commit automatiquement chaque modification de fichier** sur une branche locale nommée d'après le module en cours, avec des messages génériques — comportement de l'environnement, pas une action manuelle de l'utilisateur. Ne pas s'en étonner ; les commits explicites plus descriptifs restent utiles en plus.

## Roadmap et état d'avancement

Voir [`ROADMAP.md`](ROADMAP.md) pour le détail complet. État au moment de la rédaction de ce fichier :

- ✅ **Module 1 terminé** : modèle agentless/push-based d'Ansible (vs Terraform, provisioning avec state), commandes ad-hoc (`ansible ... -m ping/command/shell`), notion de `changed`, différence `command` (pas de shell, testé avec un pipe `|` qui échoue) vs `shell` (passe par `/bin/sh`, le pipe fonctionne).
- ✅ **Module 2 terminé, approfondi au-delà du minimum** : `01-bases/inventory.ini` (+ `inventory.yml` équivalent, gardé volontairement en double pour la pédagogie from-scratch), `ansible.cfg` (inventaire par défaut), `group_vars/`+`host_vars/` (organisation standard, précédence host > group vérifiée), `ansible-inventory --graph/--list/--host`, patterns de ciblage (`web*`, `all:!dbservers`, `webservers:&critical`), deux familles de variables (spéciales `ansible_*` auto-consommées vs perso via `{{ }}`). Erreurs réelles rencontrées et documentées dans le README : précédence ambiguë entre deux groupes définissant la même variable (résolue via `--list`), fichier `group_vars/observers.yml` mal nommé (typo pour `dbservers.yml`, ignoré silencieusement sans erreur car ne correspond à aucun groupe). `01-bases/README.md` complet, regroupant Modules 1 + 2.
- ✅ **Module 3 terminé, approfondi au-delà du minimum** : `01-bases/playbook.yml` (3 tâches : `file`, `copy`, `command`+`creates`), structure play/tasks, `{{ playbook_dir }}`, idempotence prouvée sur plusieurs runs consécutifs pour chaque module (`file`/`copy` natifs, `command` non idempotent par défaut, `command`+`creates` idempotent artificiellement), `--check`/`--diff`/`--syntax-check`/`-v`. Piège important retenu : `command`/`shell` ne supportent pas `--check` (tâche skippée, pas simulée) — `--check` n'est fiable que pour les modules déclaratifs. 4 vraies erreurs rencontrées et documentées dans le README : clé YAML `tasks` dupliquée (écrasement silencieux), chemin relatif au cwd au lieu du playbook, `touch` confondu avec un module/paramètre, `creates` collé dans la valeur de `cmd:` au lieu d'être une clé séparée. `01-bases/README.md` complet, regroupant Modules 1 + 2 + 3.
- 🔜 **Module 4 à venir** : préparer des conteneurs Docker avec SSH comme cibles (début Partie 2 — Ansible ne tournera plus seulement en local).
- ⬜ Modules 5 à 14 : voir `ROADMAP.md` (connexion SSH réelle, groupes multiples, playbooks avancés avec variables/facts/handlers/templates/vault, roles, projet de synthèse Nginx, bonnes pratiques).

**Mettre à jour cette section au fur et à mesure de la progression**, pour que la prochaine session reprenne au bon endroit.
