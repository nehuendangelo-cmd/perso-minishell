# Plan de travail — Backend Minishell

> Fichier à lire à chaque début de session, avec CLAUDE.md.
> Cocher les cases au fur et à mesure de l'avancement.

---

## 0. Pré-requis — Synchronisation avec le frontend

- [x] Définir la structure `t_cmd` avec le partenaire
  - Quels champs ? (`cmd_name`, `argv[]`, `redirs_in`, `redirs_out`, ...)
  - Comment les pipes sont représentés ? (liste chaînée ? nœuds AST ?)
  - Comment les redirections sont stockées dans la structure ?
- [x] Comprendre comment l'AST est traversé (inorder ?)
- [x] Valider avec le partenaire le contrat d'interface avant de coder
- [x] Fusionner les branches parsing + executor dans `main` (Makefile unifié, minishell.h commun)
- [x] Aligner les enums (`e_token_type` avec `TOK_*`, `e_redir_type` pour l'executor)
- [x] Remplacer `t_env` (liste chaînée) par `char **envp` dans le parsing

---

## 1. Executor simple (sans pipe, sans redir)

- [x] Implémenter `fork()` + `execve()`
- [x] Résolution du chemin via `PATH` (parcourir les répertoires du PATH)
- [x] Gérer `waitpid()` et récupérer le code de retour
- [x] Gérer le cas commande non trouvée (erreur + exit code 127)
- [x] Gérer le cas fichier non exécutable (erreur + exit code 126)
- [ ] Tester avec `/bin/ls`, `/bin/echo`, etc.

**Points de vigilance :**
- L'expansion des variables doit se faire **au moment de l'exécution**, pas au parsing
  (permet `export test="hello" && echo $test` de fonctionner)
- Vérifier les valeurs de retour de tous les syscalls

---

## 2. Builtins

> Les builtins s'exécutent **dans le processus courant** (sans fork)

### 2.1 Builtins simples

- [x] `echo` — avec option `-n` (pas de newline)
- [x] `pwd` — affiche le répertoire courant
- [x] `env` — affiche toutes les variables d'environnement

### 2.2 Builtins de navigation/env

- [x] `cd` — chemin relatif et absolu
  - Mettre à jour `$PWD` ET `$OLDPWD`
  - Gérer `cd` sans argument → aller dans `$HOME`
  - Gérer `cd -` → aller dans `$OLDPWD`
- [x] `export` — créer/modifier des variables d'env
  - Valider le nom : commence par lettre ou `_`, contient lettres/chiffres/`_`
  - `export var = "value"` → erreur (espaces autour de `=`)
  - `export 1var` → erreur (nom invalide)
  - `export` sans argument → affiche les variables exportées (comme bash)
- [x] `unset` — supprimer une variable d'env
- [x] `exit` — quitter le shell
  - `exit` sans arg → exit code du dernier processus
  - `exit N` → exit code N
  - Trop d'arguments → erreur

---

## 3. Variables d'environnement

- [x] Stocker l'environnement (copie de `envp` au démarrage)
- [x] Expansion `$VAR` dans les arguments et les redirections
- [x] Expansion `$?` (code retour de la dernière commande)
- [ ] Expansion dans les doubles quotes `"$VAR"` (variable expandée)
- [ ] Pas d'expansion dans les simples quotes `'$VAR'` (littéral)
- [ ] Gérer `$` suivi d'un caractère non valide → `$` reste littéral

**Règles d'expansion :**
- Nom de variable : commence par lettre ou `_`, suivi de lettres/chiffres/`_`
- `$` suivi d'autre chose → pas d'expansion
- Ordre : d'abord `$VAR`, ensuite `*` (wildcards, bonus)

---

## 4. Redirections

- [x] `<` — stdin depuis un fichier (infile)
- [x] `>` — stdout vers un fichier (écrasement)
- [x] `>>` — stdout vers un fichier (append)
- [x] `<<` — heredoc

**Edge cases redirections :**
- Plusieurs infiles/outfiles dans une même commande : seul le **dernier** est utilisé
  mais tous doivent être ouverts (erreur si l'un est invalide, même s'il ne sera pas utilisé)
- Redirection `< infile` dans la 2ème commande d'un pipe → remplace l'entrée du pipe
- Redirection `> outfile` dans la 1ère commande d'un pipe → remplace la sortie du pipe
- Nom de fichier vide (`\0`) → erreur, le fichier n'est pas créé
- Expansion de variables dans les noms de fichiers de redirection

### 4.4 Heredoc (`<<`)

- [x] Demander l'input à l'utilisateur jusqu'au délimiteur
- [x] Les heredocs ont **priorité sur le reste** : traités avant l'exécution
- [ ] Si une erreur de syntaxe **après** un heredoc → l'input heredoc est quand même demandé
- [ ] Si une erreur de syntaxe **avant** un heredoc → l'input n'est pas demandé
- [ ] Gérer `Ctrl+C` pendant la saisie d'un heredoc (fork + GNL ou readline dans un fork)

---

## 5. Pipes

- [x] Créer les pipes avec `pipe()`
- [x] `fork()` pour chaque commande du pipeline
- [x] `dup2()` pour rediriger stdin/stdout
- [x] Fermer tous les fd non utilisés (fuites de fd = bug grave)
- [x] `waitpid()` pour tous les enfants
- [x] Le parent crée tous les pipes et fork avant l'exécution (les enfants héritent)

**Edge cases pipes :**
- `ls | | grep` → syntax error near unexpected token `|`
- `ls |` → syntax error: unexpected end of file
- Commande vide entre pipes (`| |`) → syntax error, rien n'est exécuté
- `""` ou `''` entre pipes → bash cherche la commande, erreur, mais exécute le reste
- `cat | cat | ls` → comportement "normal" (tester !)

---

## 6. Signaux

- [x] `Ctrl+C` (`SIGINT`) → nouveau prompt, ne pas quitter le shell
- [x] `Ctrl+D` (EOF) → quitter le shell proprement (readline retourne NULL)
- [x] `Ctrl+\` (`SIGQUIT`) → ignoré en mode interactif (`SIG_IGN`)
- [x] Comportement différent dans un processus enfant (remettre `SIG_DFL` pour SIGINT/SIGQUIT dans les forks)
- [x] Remplacer `signal()` par `sigaction()` (exigé par le sujet)
- [x] Handler de signal : utilise uniquement des fonctions **async-signal-safe** (`write()`, pas de `printf()`)
- [x] Variable globale : une seule (`g_signal`), uniquement pour stocker le signal reçu

**Comportement attendu :**
- `Ctrl+C` sur prompt vide → nouvelle ligne + nouveau prompt
- `Ctrl+C` avec texte en cours → vider le buffer, nouvelle ligne + nouveau prompt
- `Ctrl+D` sur prompt vide → quitter le shell
- `Ctrl+D` avec texte en cours → ne rien faire
- `Ctrl+\` dans tous les cas → ne rien faire (en mode interactif)
- `Ctrl+C` pendant `cat` (bloquant) → terminer cat, retour au prompt
- `Ctrl+\` pendant `cat` → core dump du processus enfant (comportement bash)

---

## 7. Gestion des erreurs de syntaxe

- [ ] Double pipe : `ls | | grep` → `syntax error near unexpected token '|'`
- [ ] Pipe non terminé : `ls |` → `syntax error: unexpected end of file`
- [ ] Redirection sans fichier : `ls >>` → `syntax error near unexpected token 'newline'`
- [ ] Si **plusieurs** erreurs de syntaxe → afficher seulement la **première**
- [ ] Si erreur de syntaxe → **rien n'est exécuté** (sauf heredoc si placé avant l'erreur)

---

## 8. Gestion mémoire & norme

- [ ] Aucune fuite mémoire (valgrind)
- [ ] Norminette 42 sur tous les fichiers
- [ ] Pas plus d'une variable globale (pour les signaux uniquement)
- [ ] Vérifier les valeurs de retour de tous les syscalls
- [ ] Pas de `exit()` dans les fonctions qui ne le prévoient pas

---

## Grille de correction (checklist evaluation)

> À utiliser pour la soutenance

- [x] Compile sans erreur avec `-Wall -Wextra -Werror`
- [ ] Le Makefile ne re-link pas
- [ ] Commande simple avec chemin absolu (`/bin/ls`)
- [ ] Variable globale : une seule, pour les signaux
- [ ] Commande vide → pas de crash
- [ ] `echo` avec et sans `-n`
- [ ] `exit` avec et sans arguments
- [ ] `echo $?` affiche le bon code retour
- [ ] Signaux : `Ctrl+C`, `Ctrl+D`, `Ctrl+\` (voir section 6)
- [ ] Double quotes (sauf `$`)
- [ ] Single quotes (tout littéral, y compris `$USER`)
- [ ] `env` affiche les variables
- [ ] `export` crée/modifie des variables (vérifier avec `env`)
- [ ] `unset` supprime des variables
- [ ] `cd` avec chemins relatifs et absolus, `.` et `..`
- [ ] `pwd` dans différents répertoires
- [ ] Chemin relatif pour exécuter des commandes
- [ ] `PATH` : commandes sans chemin, `unset $PATH`, `PATH` multiple
- [ ] Redirections `<` `>` `>>` `<<`
- [ ] Pipes : `cat file | grep bla | more`
- [ ] Mix pipes + redirections
- [ ] Historique (flèches haut/bas)
- [ ] `echo "$USER"` affiche la valeur de USER
- [ ] `echo '$USER'` affiche `$USER` littéralement

---

## Workflow Git

### Branches
| Branche | Rôle |
|---------|------|
| `main` | Code stable, validé, ne jamais push directement sans review |
| `dev-executor` | **Ta branche** — tout ton travail backend ici |
| `dev-parser` | Branche du partenaire (frontend) |

### Règles
- **Toujours travailler sur `dev-executor`**
- Vérifier la branche courante en début de session : `git branch`
- Ne jamais commit sur `main` directement
- Merger sur `main` seulement quand une fonctionnalité est **complète et testée**

### Quand commiter ?
- Dès qu'une fonctionnalité atomique est terminée (ex: `echo` builtin, résolution PATH...)
- Avant de changer de contexte ou de terminer une session
- Jamais un commit cassé (code qui compile pas / crash évident)

### Convention de commit
```
type(scope): description courte

Exemples :
feat(executor): add PATH resolution
feat(builtins): implement echo with -n option
feat(builtins): implement cd with PWD/OLDPWD update
feat(redirections): handle < and > redirections
fix(pipes): close unused file descriptors
fix(signals): use sigaction instead of signal
refactor(env): extract env copy to ft_env_copy
```

### Push sur main
- Seulement après validation complète d'une étape du PLAN.md
- Merge `dev-executor` → `main` (pas de force push)
- Après le merge : retourner sur `dev-executor`

---

## Ressources clés

- [Shell Command Language (POSIX)](https://pubs.opengroup.org/onlinepubs/9799919799/)
- [Bash reference manual](https://www.gnu.org/software/bash/manual/html_node/index.html)
- [Writing your own shell (PDF)](https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf)
- [signal-safety(7)](https://www.man7.org/linux/man-pages/man7/signal-safety.7.html)
- [800 tests minishell](https://docs.google.com/spreadsheets/d/1uJHQu0VPsjjBkR4hxOeCMEt3AOM1Hp_SmUzPFhAH-nA/edit?gid=0#gid=0)
- [Tester minishell](https://github.com/zstenger93/42_minishell_tester)
