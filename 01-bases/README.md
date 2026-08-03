# 01-bases — Modèle agentless, commandes ad-hoc, inventaire

Ce module couvre les points 1 et 2 de la [`ROADMAP`](../ROADMAP.md) : comprendre comment Ansible fonctionne sans rien installer sur les cibles, puis apprendre à décrire ces cibles dans un inventaire plutôt que de les taper à la main à chaque commande.

## 1. Le modèle agentless / push-based

Contrairement à des outils qui installent un agent permanent sur chaque machine gérée (modèle *pull*, où l'agent va chercher sa configuration tout seul), Ansible ne installe **rien** sur les cibles. Depuis le poste de contrôle (cette VM), il se connecte à la cible (en local ici, en SSH plus tard), y copie temporairement un petit script Python qui exécute l'action demandée, puis le supprime. C'est le modèle **push** : le poste de contrôle pousse l'action vers la cible, à la demande, plutôt que la cible qui tire (*pull*) une configuration en continu.

Conséquence concrète : pas de démon à maintenir, pas de port dédié à ouvrir sur la cible (juste SSH, déjà présent partout) — la seule dépendance côté cible est un interpréteur Python.

## 2. Commandes ad-hoc

Une commande **ad-hoc** exécute une seule action, ponctuelle, sans écrire de fichier — par opposition à un *playbook* (Module 3), qui décrit une séquence d'actions réutilisable. Syntaxe générale :

```
ansible <cible> -i <inventaire> -m <module> -a "<arguments du module>"
```

- `<cible>` : un hôte, un groupe, ou `all`.
- `-m <module>` : quel module Ansible exécuter (`ping`, `command`, `shell`, `debug`...). Un module Ansible est une unité d'action réutilisable — l'équivalent d'une fonction : il prend des arguments, fait une chose précise, et renvoie un résultat structuré (JSON), que la commande soit lancée en ad-hoc ou depuis un playbook.
- `-a "..."` : les arguments passés au module.

Modules vus :
- **`ping`** : pas un ping réseau (ICMP) — un module qui vérifie qu'Ansible peut se connecter à la cible et y exécuter du Python. Répond `pong` si tout va bien.
- **`command`** : exécute une commande directement (`execve`), **sans passer par un shell**. Ça veut dire que les fonctionnalités propres au shell (pipes `|`, redirections `>`, variables d'environnement `$VAR`, wildcards `*`) ne fonctionnent **pas** — elles sont transmises telles quelles au programme comme de simples arguments, sans être interprétées.
- **`shell`** : exécute la commande via `/bin/sh`, donc pipes/redirections/variables fonctionnent normalement, comme dans un terminal.

**Piège rencontré et vérifié réellement** : une commande avec un pipe (`... | grep ...`) échoue avec `command` (le `|` est traité comme un argument littéral, pas comme un opérateur) et réussit avec `shell` (le `/bin/sh` interprète le pipe). Règle pratique : utiliser `command` par défaut (plus prévisible, pas d'injection shell) et ne passer à `shell` que si on a explicitement besoin d'une fonctionnalité shell.

**`changed`** : chaque résultat de module renvoie un champ `changed: true/false`. `false` signifie que le module a déterminé que l'état de la cible était déjà celui demandé — rien n'a été modifié (concept d'**idempotence**, approfondi au Module 3). Un module comme `command`/`shell` ne sait pas juger ça (il exécute une commande brute, sans état à comparer) et renverra `changed: true` à chaque exécution, contrairement à des modules déclaratifs comme `package` ou `service`.

## 3. L'inventaire

L'inventaire est la liste des machines qu'Ansible connaît, avec leurs éventuels regroupements et paramètres de connexion. Sans lui, il faudrait retaper l'adresse de chaque machine à la main sur chaque commande.

### Syntaxe INI

Fichier [`inventory.ini`](inventory.ini) de ce module (version actuelle — les variables `message` ne sont plus ici, voir plus bas) :

```ini
[webservers]
web1 ansible_connection=local

[dbservers]
db1 ansible_connection=local

[critical]
web1
```

Règles du format :
- `[nom_groupe]` ouvre un groupe ; tout ce qui suit (jusqu'au `[...]` suivant) lui appartient.
- **L'indentation n'a aucun sens** en INI (contrairement à YAML) — le parseur découpe chaque ligne par espaces/tabulations, peu importe le nombre d'espaces devant.
- Une ligne sous `[nom_groupe]` = un hôte, écrit sur une seule ligne : nom/alias d'abord, puis ses variables en `clé=valeur` séparées par des espaces.
- `[nom_groupe:vars]` (plus utilisé dans ce fichier, mais toujours valide) définirait des variables communes à tous les hôtes du groupe, sans les répéter sur chaque ligne d'hôte.
- Un hôte peut être listé dans plusieurs groupes sans redéclarer ses variables (`web1` réapparaît seul dans `[critical]` — il garde son `ansible_connection` défini dans `[webservers]`).

Deux groupes toujours présents implicitement, jamais déclarés : `@all` (tous les hôtes de l'inventaire) et `@ungrouped` (hôtes déclarés hors de tout `[groupe]`). Visualisables avec `ansible-inventory --graph`.

**Un même hôte peut appartenir à plusieurs groupes.** Vérifié en pratique : `ansible all` n'exécute un hôte physique **qu'une seule fois**, même s'il est membre de deux groupes — Ansible déduplique par hôte, pas par couple (groupe, hôte).

**Le groupe ciblé sur la ligne de commande n'est qu'un filtre, pas une portée de variables.** Un hôte hérite des variables de **tous** les groupes dont il est membre, pas seulement de celui qu'on cible dans la commande. Vérifié avec `ansible_connection=local` défini uniquement dans `webservers:vars` (à l'époque) : `ansible dbservers -i inventory.ini -m ping` fonctionnait quand même en connexion locale, parce que l'hôte ciblé était aussi membre de `webservers`.

### Deux familles de variables

- **Variables spéciales/réservées** (`ansible_connection`, `ansible_host`, `ansible_user`, `ansible_port`...) : lues automatiquement par le moteur de connexion d'Ansible, avant même l'exécution d'un module. On ne les "appelle" jamais explicitement — leur seule présence dans l'inventaire suffit à changer le comportement.
- **Variables personnalisées** (n'importe quel nom choisi, ex. `message`) : n'ont aucun effet tant qu'on ne les référence pas explicitement avec la syntaxe Jinja2 `{{ nom_variable }}` quelque part (ici, dans les arguments d'un module ad-hoc ; dans un playbook, ce sera pareil). Vérifié : `-a "msg={{ message }}"` interpole la valeur, `-a "msg=message"` (sans accolades) affiche le mot `message` tel quel, sans lookup.

### `ansible-inventory --list` / `--host` : l'outil de debug

`--graph` montre seulement la **structure** (qui est dans quel groupe). `--list` (JSON complet) et `--host <nom>` (un seul hôte) montrent le **résultat final** : les variables réellement résolues après fusion de toutes les sources. Réflexe à avoir dès qu'une variable ne semble pas avoir la valeur attendue — vérifier via `--list`/`--host` plutôt que de deviner.

**Piège de précédence rencontré et vérifié directement avec `--list`** : un hôte membre à la fois de `webservers` et `dbservers`, chacun définissant `message` différemment, n'obtient qu'**une seule** valeur dans `_meta.hostvars` — celle de `webservers`, qui a écrasé celle de `dbservers`. Quand un hôte hérite de la même variable depuis plusieurs groupes, Ansible fusionne les groupes dans un ordre interne (par défaut, à peu près alphabétique sur le nom du groupe) et le dernier fusionné écrase les précédents — silencieusement, sans erreur ni avertissement. **Leçon pratique** : éviter qu'un même hôte hérite d'une variable définie différemment dans deux groupes dont il est membre.

### `ansible.cfg`

Fichier [`ansible.cfg`](ansible.cfg) :

```ini
[defaults]
inventory = inventory.ini
```

Évite de répéter `-i inventory.ini` à chaque commande — Ansible cherche automatiquement ce fichier dans le répertoire courant (ou un parent). Quasi systématique à la racine d'un vrai projet Ansible.

### `group_vars/` et `host_vars/` — l'organisation standard des variables

Plutôt que d'entasser les variables dans l'inventaire (`[groupe:vars]`), la pratique standard est de les séparer dans des fichiers YAML dédiés, détectés **automatiquement** par Ansible :
- `group_vars/<nom_du_groupe>.yml` — variables pour tous les hôtes de ce groupe.
- `host_vars/<nom_de_l_hote>.yml` — variables pour un hôte précis.

Contenu actuel :

[`group_vars/webservers.yml`](group_vars/webservers.yml) :
```yaml
message: "Je suis un serveur web"
```
[`group_vars/dbservers.yml`](group_vars/dbservers.yml) :
```yaml
message: "Je suis un serveur de base de données"
```
[`host_vars/web1.yml`](host_vars/web1.yml) :
```yaml
message: "Message spécifique à web1, prioritaire sur le groupe"
```

Syntaxe YAML de base : `clé: valeur`, une variable par ligne, pas de `=`, les guillemets sont optionnels (utiles surtout avec des caractères spéciaux).

**Deux erreurs réellement rencontrées :**

1. **Faute de frappe silencieuse** : un premier essai avait créé `group_vars/observers.yml` au lieu de `dbservers.yml` (réflexe de complétion venu d'habitudes de programmation). Résultat : `db1` n'avait plus de `message` du tout dans `ansible-inventory --list`, **sans aucune erreur ni avertissement** — le nom du fichier doit correspondre *exactement* à un nom de groupe existant, sinon Ansible ignore silencieusement le fichier. Diagnostiqué via `ls group_vars/` + `cat`, corrigé en renommant le fichier.
2. **Précédence host > group vérifiée** : `host_vars/web1.yml` définit son propre `message`, différent de celui de `group_vars/webservers.yml`. Confirmé avec `--list` : c'est la valeur de `host_vars/` qui gagne — règle simple et non ambiguë (plus spécifique l'emporte sur plus général), contrairement au conflit entre deux groupes vu plus haut, qui dépend d'un ordre de fusion peu intuitif.

### Format YAML de l'inventaire

L'INI n'est qu'un des deux formats supportés. Fichier [`inventory.yml`](inventory.yml), strictement équivalent à `inventory.ini` (structure uniquement — les variables restent dans `group_vars`/`host_vars`, communes aux deux formats) :

```yaml
all:
  children:
    webservers:
      hosts:
        web1:
          ansible_connection: local
    dbservers:
      hosts:
        db1:
          ansible_connection: local
```

- `all` : groupe racine, implicite en INI mais explicite ici.
- `children:` : sous-groupes de `all`.
- Chaque groupe a sa propre clé `hosts:`, sous laquelle chaque hôte est une clé, avec ses variables indentées dessous. **Ici l'indentation compte**, contrairement à l'INI.

Vérifié : `ansible-inventory -i inventory.yml --list` et `ansible-inventory -i inventory.ini --list` produisent un JSON strictement identique. `ansible.cfg` pointe sur `inventory.ini`, qui reste le fichier utilisé par défaut dans ce module ; `inventory.yml` est conservé comme référence du format alternatif.

### Patterns de ciblage avancés

Au-delà d'un simple nom de groupe ou `all`, la cible d'une commande `ansible` accepte des patterns combinables (guillemets simples nécessaires pour empêcher le shell d'interpréter `!`, `&`, `*` avant Ansible) :

- **Wildcard** : `ansible 'web*' -m ping` → tous les hôtes dont le nom commence par `web`.
- **Exclusion (`!`)** : `ansible 'all:!dbservers' -m ping` → tout `all` sauf le groupe `dbservers`.
- **Intersection (`&`)** : `ansible 'webservers:&critical' -m ping` → seulement les hôtes présents dans **les deux** groupes à la fois (testé avec le groupe `critical`, qui ne contient que `web1`).
- **Intersection vide** : `ansible 'dbservers:&critical' -m ping` (aucun hôte commun) → pas d'erreur bloquante, juste `[WARNING]: No hosts matched, nothing to do`, sortie propre.

## Commandes de référence — inventaire

```bash
cd 01-bases
ansible web1 -m ping                                    # ansible.cfg fournit l'inventaire par défaut
ansible-inventory --graph                                # structure
ansible-inventory --list                                 # variables résolues (JSON complet)
ansible-inventory --host web1                             # variables résolues, un seul hôte
ansible all -m debug -a "msg={{ message }}"               # utiliser une variable perso
ansible 'web*' -m ping                                    # wildcard
ansible 'all:!dbservers' -m ping                           # exclusion
ansible 'webservers:&critical' -m ping                     # intersection
ansible-inventory -i inventory.yml --list                  # même inventaire, format YAML
```

## 4. Premier playbook, idempotence

Une commande ad-hoc exécute **une** action ponctuelle, jamais sauvegardée. Un **playbook** est un fichier YAML qui décrit une **séquence** de tâches, réutilisable et versionnée.

### Structure

Fichier [`playbook.yml`](playbook.yml) de ce module (version finale) :

```yaml
- name: Create a file on webserver
  hosts: webservers
  tasks:
    - name: S'assurer que le dossier test-dir existe
      ansible.builtin.file:
        path: "{{ playbook_dir }}/test-dir"
        state: directory

    - name: Creation d'un fichier à l'intérieur du dossier test-dir
      ansible.builtin.copy:
        content: "{{ message }}"
        dest: "{{ playbook_dir }}/test-dir/test-file.txt"

    - name: Afficher la date avec le module command
      ansible.builtin.command:
        cmd: touch "{{ playbook_dir }}/test-dir/test-file.txt"
        creates: "{{ playbook_dir }}/test-dir/test-file.txt"
```

- Le fichier est une **liste** de "plays" (le tiret au tout début). Une play applique un ensemble de `tasks:` à une cible (`hosts:`).
- Chaque tâche appelle un module (les mêmes qu'en ad-hoc) avec ses paramètres en YAML au lieu de `-a "clé=valeur"`. `name:` est juste une étiquette affichée à l'exécution, sans effet fonctionnel.
- **Ici l'indentation est structurelle** (contrairement à l'INI de l'inventaire) — 2 espaces par niveau, pas de tabulations.
- `{{ playbook_dir }}` : variable spéciale qui pointe toujours vers le dossier contenant le fichier `.yml` du playbook, peu importe d'où la commande `ansible-playbook` est lancée.
- La tâche `copy` réutilise `{{ message }}`, définie dans `host_vars/web1.yml` (Module 2) — même mécanisme de variables, appliqué cette fois dans un playbook plutôt qu'en ad-hoc.

À chaque exécution, Ansible insère automatiquement une tâche `Gathering Facts` en tête de chaque play (module `setup` en coulisses) : elle collecte des infos sur la cible (OS, IP...) avant de commencer — non écrite par nous, approfondie au Module 7.

### Idempotence

Un module/playbook est **idempotent** si l'exécuter plusieurs fois de suite ne produit un changement réel qu'à la première fois — les exécutions suivantes constatent que l'état voulu existe déjà (`changed: false`) sans rien modifier. Essentiel en pro : ça permet de relancer un playbook sans risque, à tout moment, sans se demander ce qu'il va casser.

Vérifié en pratique sur les 3 tâches de ce playbook, sur plusieurs exécutions consécutives :
- **`file`** et **`copy`** : `changed: true` au premier run, `changed: false` (affiché `ok`) à tous les suivants. Ces modules **comparent** l'état actuel à l'état voulu avant d'agir — idempotence native.
- **`command`** (avec `cmd: touch ...`, **sans** `creates:`) : `changed: true` à **chaque** run, y compris le 3e, alors que rien ne change réellement. `command`/`shell` ne comparent aucun état — ils rejouent la commande brute et rapportent `changed: true` dès que l'exécution réussit (code retour 0). **Non idempotent par défaut.**
- **`command` avec `creates: "<chemin>"`** : ajouté ensuite. Dit à Ansible "n'exécute cette commande que si ce fichier n'existe pas encore". Résultat : `ok`/`changed: false` sur 3 runs consécutifs, comme `file`/`copy` — idempotence obtenue *artificiellement*, par une simple vérification d'existence de fichier, pas par une vraie comparaison d'état comme le fait `file` nativement. Différence visible avec un skip par condition `when:` (Module 7) : ici la tâche s'exécute réellement et **décide elle-même** de ne rien faire (`ok`), ce n'est pas un `skipping` externe.

### `--check`, `--diff`, `--syntax-check`, `-v`

- **`--check`** : simule un playbook sans jamais appliquer les changements pour de vrai. Vérifié : 3 exécutions `--check` consécutives affichaient toutes `changed: true` pour les tâches `file`/`copy` (preuve que rien n'était réellement appliqué), puis la première exécution réelle (sans `--check`) a créé les fichiers pour de bon.
  **Piège rencontré** : `command`/`shell` ne supportent **pas** `--check` par défaut — la tâche est **sautée** (`skipping`), pas simulée, parce qu'Ansible ne peut pas deviner l'effet d'une commande brute sans l'exécuter. `--check` n'est donc pas un filet de sécurité universel : fiable pour les modules déclaratifs, pas pour `command`/`shell`.
- **`--diff`** (combiné à `--check` ou non) : affiche le contenu exact qui serait/a été écrit dans un fichier (utile avec `copy`/`template`).
- **`--syntax-check`** : valide la structure YAML/Ansible du playbook sans exécuter aucune tâche — premier réflexe de debug avant de lancer un playbook.
- **`-v`** : affiche le JSON détaillé de chaque tâche (checksum, mode, owner...) — utile pour comprendre précisément ce qu'un module a fait.

### Erreurs réellement rencontrées

1. **Clé YAML dupliquée** : un premier essai avait deux blocs `tasks:` séparés dans la même play. En YAML, une clé répétée dans un même mapping n'est pas cumulée — la dernière écrase silencieusement la précédente (`[WARNING]: ... found a duplicate dict key (tasks). Using last defined value only.`). La tâche du premier bloc avait disparu de l'exécution sans erreur bloquante. Corrigé en fusionnant en une seule liste `tasks:` avec plusieurs entrées.
2. **Chemin relatif au mauvais répertoire** : `path: './01-bases/test-dir'` lancé depuis `~/ansible-learning/01-bases/` a créé `01-bases/01-bases/test-dir` — un chemin relatif dans un module est résolu par rapport au **répertoire courant d'où `ansible-playbook` est lancé**, pas par rapport à l'emplacement du fichier playbook. Corrigé avec la variable spéciale `{{ playbook_dir }}`, toujours fiable quel que soit le cwd.
3. **`touch` confondu avec un module ou un paramètre** : `touch` est une commande shell, ni un module Ansible (`couldn't resolve module/action 'touch'`), ni un paramètre du module `command` (`Unsupported parameters ... touch`). Le module `command` n'a pas de paramètres décrivant un état voulu comme `file` (`path`/`state`) — il prend juste une commande brute (`cmd:` ou forme libre).
4. **`creates` collé dans la valeur de `cmd:`** : `cmd: creates "{{ ... }}"` fait de `creates` un mot du texte de la commande, pas une clé YAML — Ansible a essayé d'exécuter un programme nommé `creates`, échec (`Errno 2`). `creates:` doit être une clé **séparée**, sœur de `cmd:`, au même niveau d'indentation.

## Commandes de référence — playbook

```bash
ansible-playbook playbook.yml --syntax-check     # valide sans exécuter
ansible-playbook playbook.yml --check            # simule sans appliquer (sauf command/shell : skip)
ansible-playbook playbook.yml --check --diff     # simule + montre le contenu qui changerait
ansible-playbook playbook.yml -v                 # exécution réelle, détails JSON par tâche
ansible-playbook playbook.yml                    # exécution réelle
```
