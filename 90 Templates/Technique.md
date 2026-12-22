<%*
const parts = tp.file.folder(true).split("/");
let ph = parts.length > 1 && parts[0] === "20 Techniques" ? parts[1] : null;
if (!ph) { ph = await tp.system.suggester(["01 Reconnaissance", "02 Web", "03 Accès initial", "04 PrivEsc Linux", "05 PrivEsc Windows", "06 Active Directory", "07 Pivot & Mouvement latéral", "08 Post-exploitation"], ["01 Reconnaissance", "02 Web", "03 Accès initial", "04 PrivEsc Linux", "05 PrivEsc Windows", "06 Active Directory", "07 Pivot & Mouvement latéral", "08 Post-exploitation"], false, "Phase ?"); await tp.file.move("20 Techniques/" + ph + "/" + tp.file.title); }
-%>
---
type: technique
phase: <% ph.slice(3) %>
mitre: 
statut: a-revoir
tags: [type/technique]
---
# <% tp.file.title %>

## Principe
<!-- En 2-3 phrases, avec tes mots : pourquoi ça marche ? -->

## Prérequis
- Concepts : [[ ]]
- Accès / conditions nécessaires :

## Exploitation
```bash

```

## Détection & mitigation
- 

## Pratiquée dans
```dataview
LIST FROM "40 Writeups" WHERE contains(file.outlinks, this.file.link)
```

## Flashcards
#flashcards/techniques


## Sources
- 
