<%*
const parts = tp.file.folder(true).split("/");
let dm = parts.length > 1 && parts[0] === "10 Concepts" ? parts[1] : null;
if (!dm) { dm = await tp.system.suggester(["Réseau", "Web", "Systèmes", "Active Directory", "Crypto"], ["Réseau", "Web", "Systèmes", "Active Directory", "Crypto"], false, "Domaine ?"); await tp.file.move("10 Concepts/" + dm + "/" + tp.file.title); }
-%>
---
type: concept
domaine: <% dm %>
statut: a-revoir
tags: [type/concept]
---
# <% tp.file.title %>

## En une phrase


## Comment ça marche


## Intérêt en sécurité offensive
- Techniques liées : [[ ]]

## Flashcards
#flashcards/concepts


## Sources
- 
