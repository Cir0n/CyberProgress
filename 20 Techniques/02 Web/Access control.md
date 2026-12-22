---
type: technique
phase: Web
categorie: Server-side
statut: a-apprendre
source: PortSwigger Web Security Academy
tags: [type/technique, portswigger]
---
# Access control

> [!abstract] En une phrase
> 

## Comment ça marche


## Variantes
| Variante | Contexte | Exemple |
| -------- | -------- | ------- |
|          |          |         |

## Détecter
- **Où tester** : 
- **Ce qui trahit la vuln** : 

## Exploiter — payloads
```
X-Forwarded-For: 10.0.0.1
X-Real-IP: 10.0.0.1
Client-IP: 10.0.0.1
X-Client-IP: 10.0.0.1
True-Client-IP: 10.0.0.1
Forwarded: for=10.0.0.1
```

## X-forwarded-for
Lorsqu'un une application utilise un reverse proxy (nginx, apache, etc...), l'application ne voit pas l'addresse IP de l'utilisateur elle voit l'ip du proxy, c'est le proxy qui lui transmet l'addresse IP de l'utilisateur avec les HEADER `X-forwarded-for` `Client-IP` ou `X-Real-IP`. 

### Exploitation

Si les header servent de control d'accès, il est facile pour un utilisateur de tromper l'application. En effet l'utilisateur peut facilement changer les headers qu'il envoie avec des outils comme BURP ou encore CurL. 

Il existe une plage d'IP réserver, elle sont noté dans le RFC 1918.

Si l'appli n'autorise que le LAN, on injecte une IP privée (ex. `10.0.0.1`). Attention : `127.0.0.1` est du loopback, pas du LAN

Voici le tableau : 

|Plage|Notation CIDR|Usage typique|
|---|---|---|
|10.0.0.0 → 10.255.255.255|`10.0.0.0/8`|grosses entreprises, datacenters|
|172.16.0.0 → 172.31.255.255|`172.16.0.0/12`|Docker par défaut, réseaux moyens|
|192.168.0.0 → 192.168.255.255|`192.168.0.0/16`|box internet, petits réseaux|



## Contournements (filtres, WAF)
- 

## Impact


## Mitigation
- 

## Labs
```dataview
TABLE plateforme AS "Plateforme", default(niveau, difficulte) AS "Niveau", statut AS "Statut", aide AS "Aide", date AS "Date"
FROM "40 Writeups"
WHERE sujet = this.file.link
SORT date ASC
```

## Flashcards
#flashcards/web

