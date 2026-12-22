---
type: writeup
plateforme: PortSwigger
sujet: "[[SQL injection]]"
niveau: apprentice
difficulte: apprentice
statut: en-cours
aide: seul
date: 2026-11-19
tags:
  - type/writeup
  - portswigger
---
# Querying the database type and version on MySQL and Microsoft

> [!question] Objectif du lab
> This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.
> 
> To solve the lab, display the database version string.

## 1. Analyse
- **Fonctionnalité ciblée** : Le filtre des categories des produit
- **Point d'entrée / paramètre** : l'url 
- **Hypothèse** : on devrait trouver les donnée sur le type et la version du SGBD

## 2. Démarche
<!-- requêtes Burp clés, ce que tu as testé, ce qui n'a PAS marché et pourquoi -->
J'ai tester : 
```http
https://0afa00b604bb800d8101f24100df00d0.web-security-academy.net/filter?category=Lifestyle' UNION SELECT @@version--

```
ça ne marche pas j'esaie alors de deviner le nombre de colonne avec le Null 

```http
https://0afa00b604bb800d8101f24100df00d0.web-security-academy.net/filter?category=Lifestyle' UNION SELECT Null, Null, Null, Null--

```
Ne marche pas non plus 
Je teste avec le order by 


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

