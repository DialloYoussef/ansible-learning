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

Fichier [`inventory.ini`](inventory.ini) de ce module :

```ini
[webservers]
web1 ansible_connection=local

[webservers:vars]
message="Je suis un serveur web"

[dbservers]
db1 ansible_connection=local

[dbservers:vars]
message="Je suis un serveur de base de données"
```

Règles du format :
- `[nom_groupe]` ouvre un groupe ; tout ce qui suit (jusqu'au `[...]` suivant) lui appartient.
- **L'indentation n'a aucun sens** en INI (contrairement à YAML) — le parseur découpe chaque ligne par espaces/tabulations, peu importe le nombre d'espaces devant.
- Une ligne sous `[nom_groupe]` = un hôte, écrit sur une seule ligne : nom/alias d'abord, puis ses variables en `clé=valeur` séparées par des espaces.
- `[nom_groupe:vars]` définit des variables communes à **tous** les hôtes de ce groupe, sans les répéter sur chaque ligne d'hôte.

Deux groupes toujours présents implicitement, jamais déclarés : `@all` (tous les hôtes de l'inventaire) et `@ungrouped` (hôtes déclarés hors de tout `[groupe]`). Visualisables avec `ansible-inventory -i inventory.ini --graph`.

**Un même hôte peut appartenir à plusieurs groupes.** Vérifié en pratique : `ansible all` n'exécute un hôte physique **qu'une seule fois**, même s'il est membre de deux groupes — Ansible déduplique par hôte, pas par couple (groupe, hôte).

**Le groupe ciblé sur la ligne de commande n'est qu'un filtre, pas une portée de variables.** Un hôte hérite des variables de **tous** les groupes dont il est membre, pas seulement de celui qu'on cible dans la commande. Vérifié avec `ansible_connection=local` défini uniquement dans `webservers:vars` : `ansible dbservers -i inventory.ini -m ping` fonctionne quand même en connexion locale, parce que l'hôte `localhost` était aussi membre de `webservers`.

### Deux familles de variables — piège rencontré

- **Variables spéciales/réservées** (`ansible_connection`, `ansible_host`, `ansible_user`, `ansible_port`...) : lues automatiquement par le moteur de connexion d'Ansible, avant même l'exécution d'un module. On ne les "appelle" jamais explicitement — leur seule présence dans l'inventaire suffit à changer le comportement.
- **Variables personnalisées** (n'importe quel nom choisi, ex. `message`) : n'ont aucun effet tant qu'on ne les référence pas explicitement avec la syntaxe Jinja2 `{{ nom_variable }}` quelque part (ici, dans les arguments d'un module ad-hoc ; dans un playbook, ce sera pareil). Vérifié : `-a "msg={{ message }}"` interpole la valeur, `-a "msg=message"` (sans accolades) affiche le mot `message` tel quel, sans lookup.

**Piège de précédence rencontré en le testant** : un premier essai avait `localhost` membre à la fois de `webservers` et `dbservers`, chacun définissant `message` avec une valeur différente. Résultat : Ansible n'a affiché qu'**une seule** réponse (un seul hôte physique = une seule exécution), avec la valeur de `webservers` qui l'a emporté sur celle de `dbservers`. Quand un hôte hérite de la même variable depuis plusieurs groupes, Ansible fusionne les groupes dans un ordre interne (par défaut, à peu près alphabétique sur le nom du groupe) et le dernier fusionné écrase les précédents — silencieusement, sans erreur ni avertissement. **Leçon pratique** : éviter qu'un même hôte hérite d'une variable définie différemment dans deux groupes dont il est membre ; en cas de besoin réel de différenciation, préférer des hôtes/groupes disjoints ou des `host_vars` dédiées.

Le test a été refait correctement avec deux hôtes distincts (`web1` et `db1`, alias arbitraires puisque `ansible_connection=local` ne résout aucune adresse réseau) : une seule commande `ansible all -i inventory.ini -m debug -a "msg={{ message }}"` a bien renvoyé deux réponses différentes, une par hôte — démonstration de l'intérêt réel des variables : un seul code générique, un comportement qui s'adapte par cible.

## Commandes de référence

```bash
cd 01-bases
ansible webservers -i inventory.ini -m ping
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m debug -a "msg={{ message }}"
```
