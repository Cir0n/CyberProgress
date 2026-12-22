---
type: writeup
plateforme: Root-Me
difficulte: easy
cible: web
statut: termine
date: 2026-12-04
techniques:
tags:
  - type/writeup
  - rootme
sujet: "[[Access control]]"
---
# Contournement de filtrage IP

> [!info] Cible
> **Lien** : https://www.root-me.org/fr/Challenges/Web-Serveur/HTTP-Contournement-de-filtrage-IP

## 1. Hypothèse

Il s'agit d'un challenge  niveau facile, il filtre par IP et nous renvoi un message : votre ip <l'ip> n'est pas dans le LAN, il faut donc faire croire au serveur qu'on envoie la requête depuis son lan 
On peut utiliser le header : `x-forwarded-for`

## 2. Exploitation

Utilisation de BURP pour modifier la requête et ajouter le HEADER `x-forwarded-for`
https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-For

première essaie : 
```http
X-forwarded-for: 127.0.0.1 
```
Deuxième essaie : 
```
X-forwarded-for: localhost
```
Troisème essaie :
```
X-forwarded-for: 10.0.0.1
```

![[Pasted image 20261204101728.png]]

## 3. Pourquoi ça marche

Car on fait croire au serveur qu'on vien de l'intranet via un header HTTP `X-forwarded-for`
Il traite les connexion via se header ce qui est un faible moyen de protection.

Quand un site est derrière un reverse proxy (ici NGINX), le serveur applicatif ne voit pas notre ip il voit celle du proxy. comme c'est le proxy qui ouvre la connexion TCP pour transmetre l'ip utilisateur il utilise le header `X-forwarded-for`

Les plages IP qui fonctionne : 
Il s'agit des plage d'addresse IP définie par RFC 1918 pour le LAN d'une entreprise

|Plage|Notation CIDR|Usage typique|
|---|---|---|
|10.0.0.0 → 10.255.255.255|`10.0.0.0/8`|grosses entreprises, datacenters|
|172.16.0.0 → 172.31.255.255|`172.16.0.0/12`|Docker par défaut, réseaux moyens|
|192.168.0.0 → 192.168.255.255|`192.168.0.0/16`|box internet, petits réseaux|

## 4. La faille

l'appli ne doit pas utiliser ce header mais plutot `REMOTE_ADDR` en php. car une en-tête est modifiable par l'utilisateur. 

## 5. Ce que j'ai appris
- **Techniques utilisées** : [[Access control]]
- **Outils** : [[Burp Suite]]
- **Où j'ai bloqué / fausses pistes** : localhost/127.0.0.1 = loopback, pas LAN. Le LAN = plages privées RFC 1918
- Il existe d'autre type de HEADER qui font la même chose : `X-Real-IP` ou `Client-IP`
- **À creuser** :
