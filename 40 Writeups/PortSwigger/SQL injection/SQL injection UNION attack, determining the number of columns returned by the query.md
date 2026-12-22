---
type: writeup
plateforme: PortSwigger
sujet: "[[SQL injection]]"
niveau: apprentice
difficulte: apprentice
statut: termine
aide: seul
date: 2026-10-14
tags:
  - type/writeup
  - portswigger
---
# ## Determining the number of columns returned by the query
> [!question] Objectif du lab
> This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. The first step of such an attack is to determine the number of columns that are being returned by the query. You will then use this technique in subsequent labs to construct the full attack.
> 
> To solve the lab, determine the number of columns returned by the query by performing a SQL injection UNION attack that returns an additional row containing null values.


## 1. Analyse
- **Fonctionnalité ciblée** : Le filtre par catégory
- **Point d'entrée / paramètre** : L'url, qui contient le paramètre de filtre
- **Hypothèse** : On va faire une injection SQL dans l'url et utiliser la technique UNION SELECT nulls, jusqu'a obtenir une erreur ou bien une colonne en plus qui contient seulement des nulls

## 2. Démarche
J'essaie de coller directement le UNION pour voir si cela marche
```htt
https://0a6b00e6038fb52185d263f8001b0038.web-security-academy.net/filter?category=Pets UNION SELECT nulls FROM product
```
l'appli m'a retourner une page blanche mais qui potentiellement contient le union : 
![[Pasted image 20261014100339.png]]

Après de nombreuse tentative je soupçonne que cela ne marche pas : 
```http
https://0a6b00e6038fb52185d263f8001b0038.web-security-academy.net/filter?category=Pets%20UNION%20SELECT%20nulls,%20nulls,%20nulls,%20nulls,%20nulls,%20nulls%20FROM%20product
```

Du coup je test de fermer la clause du select (car j'avais oublié de le faire avant grosse erreur)
```http
https://0a6b00e6038fb52185d263f8001b0038.web-security-academy.net/filter?category=Pets%27%20UNION%20SELECT%20Null%20FROM%20products --
```
J'obtient une internal server error 

Je décide de tester différement car je suis avantr je parter du principe qu'il étais obligatoire de connaitre la table le : FROM, maintenant je vais tester sans le FROM : 
```http
https://0a6b00e6038fb52185d263f8001b0038.web-security-academy.net/filter?category=Pets%27UNION%20SELECT%20Null--
```
J'obtient toujours une internal server error : 
![[Pasted image 20261014101556.png]]

Mais je vais quand même continuer en me disant que si je tombe sur le bon nombre de table quelque chose devrait quand même apparaitre (peut être que sur burp on  à plus d'info)
## 3. Payload / exploit final
```http
https://0a6b00e6038fb52185d263f8001b0038.web-security-academy.net/filter?category=Pets%27UNION%20SELECT%20Null,%20Null,%20Null--
```
Bingo 
## 4. Pourquoi ça marche
ça marche car l'entrer utilisateur et directement concaténer avec la requête SQL on injecte donc du code SQL, en testant avec plusieur Null, on parvient a trouver le nombre de table. 
Il y a 3 table dans cette requêtes


## 5. Ce que j'ai appris
- Il faut toujours fermer la clause SELECT 
- On est pas obliger de faire : `UNION SELECT *, * FROM` on peut juste faire : `UNION SELECT *, *` sans le `FROM`
- Il est normal d'avoir des internal server error tant qu'on à pas le même nombre de table car on effectue une requête qui n'est pas correct (pour que `UNION` soit une requête correcte il faut, entre autre, le même nombre de table que dans le SELECT initial )
  
- [x] Note [[SQL injection]] enrichie (variante, payload, détection) ✅ 2026-10-14
- [ ] 1-2 flashcards ajoutées

> [!info] Propriété `aide` : `seul` · `indice` · `solution` — sois honnête, les labs non faits seul reviennent dans « À refaire » sur [[PortSwigger]].

## Flashcards
#flashcards/web

