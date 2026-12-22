# 🛡️ Cyber Vault

> [!tip] Routine
> **Chaque jour** : note du jour (`Ctrl+P` → *Ouvrir la note du jour*), capture rapide dans `00 Inbox`.
> **Chaque semaine** : vider l'Inbox, réviser les flashcards (`Ctrl+P` → *Review flashcards*), relire les notes « à revoir ».
> Règles du vault → [[Mode d'emploi]] · Progression → [[Roadmap]]

## 📥 Inbox à trier
```dataview
LIST FROM "00 Inbox" SORT file.ctime DESC
```

## 🎯 Writeups en cours
```dataview
TABLE plateforme AS "Plateforme", difficulte AS "Difficulté", date AS "Début"
FROM "40 Writeups" WHERE statut = "en-cours" SORT date DESC
```

## ✅ Derniers writeups terminés
```dataview
TABLE plateforme AS "Plateforme", difficulte AS "Difficulté", date AS "Date"
FROM "40 Writeups" WHERE statut = "termine" SORT date DESC LIMIT 10
```

## 🧠 Techniques : théorie vs pratique
Une technique utilisée dans 0 writeup = à aller pratiquer.
```dataview
TABLE phase AS "Phase", statut AS "Statut", length(filter(file.inlinks, (l) => contains(meta(l).path, "40 Writeups"))) AS "Writeups"
FROM "20 Techniques"
SORT length(filter(file.inlinks, (l) => contains(meta(l).path, "40 Writeups"))) ASC
```

## 🔁 À revoir
```dataview
TABLE type AS "Type", file.mtime AS "Modifiée"
FROM "10 Concepts" OR "20 Techniques" OR "30 Outils"
WHERE statut = "a-revoir" SORT file.mtime ASC LIMIT 15
```

## 📊 Writeups terminés par plateforme
```dataview
TABLE WITHOUT ID key AS "Plateforme", length(rows) AS "Terminés"
FROM "40 Writeups" WHERE statut = "termine" GROUP BY plateforme
```
