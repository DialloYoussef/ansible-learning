# Roadmap — Apprentissage Ansible (A → Z)

Parcours pédagogique, étape par étape. On coche au fur et à mesure.

## Partie 1 — Bases d'Ansible (sans conteneurs, `localhost`)
- [x] 1. Qu'est-ce qu'Ansible (agentless, push-based), installation, commandes ad-hoc
- [x] 2. L'inventaire (`inventory.ini`, groupes, variables d'inventaire)
- [x] 3. Premier playbook simple, notion d'idempotence

## Partie 2 — Gestion à distance réelle (conteneurs Docker comme cibles)
- [x] 4. Préparer des conteneurs Docker avec SSH comme "serveurs" cibles
- [x] 5. Connexion SSH réelle depuis Ansible (clé dédiée, `ansible_host`/`ansible_user`/`ansible_port`)
- [x] 6. Groupes multiples, exécution ciblée

## Partie 3 — Playbooks avancés
- [x] 7. Variables, facts, conditions (`when`), boucles (`loop`)
- [x] 8. Handlers + `notify`, templates Jinja2
- [x] 9. Gestion des secrets avec `ansible-vault`

## Partie 4 — Organisation et bonnes pratiques
- [x] 10. Roles : structure standard, découpage en rôle réutilisable
- [x] 11. Projet de synthèse : Nginx sur plusieurs conteneurs via un rôle (relecture du TP du prof)
- [x] 12. Bonnes pratiques : `.gitignore` Ansible, `--check`, tags
