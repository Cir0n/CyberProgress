# Mode d'emploi du vault

## Où va quoi
| Dossier          | Contenu                                    | Question à se poser                    |
| ---------------- | ------------------------------------------ | -------------------------------------- |
| `00 Inbox`       | Capture rapide, tout ce qui n'est pas trié | « Je note vite, je trie plus tard »    |
| `01 Journal`     | Une note par jour d'apprentissage          | « Qu'ai-je fait/appris aujourd'hui ? » |
| `10 Concepts`    | Comprendre : protocoles, mécanismes, archi | « Comment ça marche ? »                |
| `20 Techniques`  | Attaquer, classé par phase                 | « Comment je l'exploite ? »            |
| `30 Outils`      | Une note par outil                         | « Comment j'utilise cet outil ? »      |
| `40 Writeups`    | Une note par box / chall / lab             | « Comment j'ai résolu ça ? »           |
| `50 Cheatsheets` | Commandes prêtes à copier                  | « Je veux juste la commande »          |
| `60 Parcours`    | Roadmap, cursus, certifs                   | « Où j'en suis ? »                     |
| `99 Archives`    | Ce qui n'est plus actif                    |                                        |

## Règles
1. **Rien à la racine** sauf Accueil et ce mode d'emploi. Nouvelle note = `00 Inbox` par défaut.
2. **Créer une note dans un dossier applique le bon modèle automatiquement** (Templater) : il te demande la plateforme / phase / domaine et range la note tout seul.
3. **Toujours lier** : un writeup → les techniques et outils utilisés ; une technique → les concepts dont elle dépend. C'est ce qui alimente le tableau « théorie vs pratique » de l'[[Accueil]].
4. **Écrire avec ses mots.** Pas de copier-coller de cours : reformuler, c'est ce qui fait retenir.
5. **Statut** : `a-apprendre` (pas encore étudié) → `a-revoir` tant que tu ne saurais pas l'expliquer sans notes, puis `ok`. Writeups : `en-cours` → `termine`.
6. **Noms de fichiers** : le nom du sujet (`Kerberoasting`, `Nmap`, `Kerberos`), le nom de la box pour un writeup. Dates au format `AAAA-MM-JJ`.
7. **Tags** : uniquement `type/...` (mis par les modèles). Le sujet, c'est le dossier et les liens.

## Flashcards (plugin Spaced Repetition)
Dans la section *Flashcards* d'une note, sous le tag déjà présent, écris une carte par ligne :
`Quel port utilise Kerberos ?::88`
Pour une carte sur plusieurs lignes : question, puis une ligne `?`, puis la réponse.
Révision : `Ctrl+P` → *Spaced Repetition: Review flashcards*.

## Reprendre une ancienne note
L'ancien vault reste dans `Documents/Obsidian Vault`. Quand tu as besoin d'un sujet, **réécris** la note ici plutôt que de la copier — c'est de la révision gratuite.
