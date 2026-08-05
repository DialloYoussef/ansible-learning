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

## Commandes de référence

```bash
ansible web1 -m setup -a "filter=ansible_distribution*"
ansible-playbook playbook.yml
```
