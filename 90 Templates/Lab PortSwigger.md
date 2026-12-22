<%*
const SUJETS = ["SQL injection", "Authentication vulnerabilities", "Path traversal", "OS command injection", "Business logic vulnerabilities", "Information disclosure", "Access control", "File upload vulnerabilities", "Race conditions", "SSRF", "XXE injection", "NoSQL injection", "API testing", "Web cache deception", "XSS", "CSRF", "CORS", "Clickjacking", "DOM-based vulnerabilities", "WebSockets", "Insecure deserialization", "Web LLM attacks", "GraphQL API vulnerabilities", "Server-side template injection", "Web cache poisoning", "HTTP Host header attacks", "HTTP request smuggling", "OAuth authentication", "JWT attacks", "Prototype pollution"];
const parts = tp.file.folder(true).split("/");
let s = parts.length > 2 && parts[1] === "PortSwigger" ? parts[2] : null;
if (!s) { s = await tp.system.suggester(SUJETS, SUJETS, false, "Sujet du lab ?"); await tp.file.move("40 Writeups/PortSwigger/" + s + "/" + tp.file.title); }
const niv = await tp.system.suggester(["Apprentice","Practitioner","Expert"], ["apprentice","practitioner","expert"], false, "Niveau ?");
-%>
---
type: writeup
plateforme: PortSwigger
sujet: "[[<% s %>]]"
niveau: <% niv %>
difficulte: <% niv %>
statut: en-cours
aide: seul
date: <% tp.date.now("YYYY-MM-DD") %>
tags: [type/writeup, portswigger]
---
# <% tp.file.title %>

> [!question] Objectif du lab
> <!-- colle l'énoncé du lab -->

## 1. Analyse
- **Fonctionnalité ciblée** : 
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
- [ ] Note [[<% s %>]] enrichie (variante, payload, détection)
- [ ] 1-2 flashcards ajoutées

> [!info] Propriété `aide` : `seul` · `indice` · `solution` — sois honnête, les labs non faits seul reviennent dans « À refaire » sur [[PortSwigger]].

## Flashcards
#flashcards/web

