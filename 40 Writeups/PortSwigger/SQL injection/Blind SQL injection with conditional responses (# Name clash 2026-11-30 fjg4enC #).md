---
type: writeup
plateforme: PortSwigger
sujet: "[[SQL injection]]"
niveau: practitioner
difficulte: practitioner
statut: en-cours
aide: seul
date: 2026-11-30
tags:
  - type/writeup
  - portswigger
---
# Blind SQL injection with conditional responses

> [!question] Objectif du lab
> <!-- colle l'énoncé du lab -->
> This lab contains a blind SQL injection vulnerability. The application uses a tracking cookie for analytics, and performs a SQL query containing the value of the submitted cookie.
> 
> The results of the SQL query are not returned, and no error messages are displayed. But the application includes a `Welcome back` message in the page if the query returns any rows.
> 
> The database contains a different table called `users`, with columns called `username` and `password`. You need to exploit the blind SQL injection vulnerability to find out the password of the `administrator` user.
> 
> To solve the lab, log in as the `administrator` user.

## 1. Analyse
- **Fonctionnalité ciblée** : Tracking Cookie et le welcome back message qui nous indique si 
- **Point d'entrée / paramètre** : 
- **Hypothèse** : 

## 2. Démarche
<!-- requêtes Burp clés, ce que tu as testé, ce qui n'a PAS marché et pourquoi -->
```http

```

## 3. Payload / exploit final
```

```

## 4. Pourquoi ça marche
<!-- l'explication côté serveur, avec tes mots -->


## 5. Ce que j'ai appris
- 
- [ ] Note [[SQL injection]] enrichie (variante, payload, détection)
- [ ] 1-2 flashcards ajoutées

> [!info] Propriété `aide` : `seul` · `indice` · `solution` — sois honnête, les labs non faits seul reviennent dans « À refaire » sur [[PortSwigger]].

## Flashcards
#flashcards/web

