<%*
const parts = tp.file.folder(true).split("/");
let p = parts.length > 1 && parts[0] === "40 Writeups" ? parts[1] : null;
if (!p) { p = await tp.system.suggester(["HackTheBox", "Root-Me", "TryHackMe", "PortSwigger", "CTF"], ["HackTheBox", "Root-Me", "TryHackMe", "PortSwigger", "CTF"], false, "Plateforme ?"); await tp.file.move("40 Writeups/" + p + "/" + tp.file.title); }
const diff = await tp.system.suggester(["Easy","Medium","Hard","Insane"], ["easy","medium","hard","insane"], false, "Difficulté ?");
const os_ = await tp.system.suggester(["Linux","Windows","Web","Autre"], ["linux","windows","web","autre"], false, "Cible ?");
-%>
---
type: writeup
plateforme: <% p %>
difficulte: <% diff %>
cible: <% os_ %>
statut: en-cours
date: <% tp.date.now("YYYY-MM-DD") %>
techniques: []
tags: [type/writeup]
---
# <% tp.file.title %>

> [!info] Cible
> **IP / URL** : 
> **Lien** : 

## 1. Énumération
```bash
nmap -sC -sV -oA nmap/initial <IP>
```

| Port | Service | Version | Notes |
| ---- | ------- | ------- | ----- |
|      |         |         |       |

## 2. Foothold


## 3. Élévation de privilèges


## 4. Flags
- [ ] user
- [ ] root

## 5. Ce que j'ai appris
- **Techniques utilisées** : [[ ]]
- **Outils** : [[ ]]
- **Où j'ai bloqué / fausses pistes** :
- **À creuser** :
