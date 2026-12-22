---
type: parcours
---
# PortSwigger Web Security Academy

> [!tip] Méthode par sujet
> 1. **Théorie** : lis le cours du sujet sur le site, puis remplis la note du sujet *avec tes mots* (principe, variantes).
> 2. **Labs** : tous les *Apprentice*, puis les *Practitioner*. Les *Expert* plus tard.
> 3. **Bloqué > 45 min** : un indice, pas la solution. Renseigne `aide` honnêtement.
> 4. **Après chaque lab** : enrichis la note du sujet (payload, détection, contournement) + 1-2 flashcards.
> 5. **Une semaine après** : refais seul les labs de la liste « À refaire ».
>
> Nouveau lab : clic droit sur `40 Writeups/PortSwigger/<sujet>` → *Nouvelle note*, nommée avec le titre du lab.

## 📈 Progression
```dataview
TABLE WITHOUT ID key AS "Sujet", length(rows) AS "Labs", length(filter(rows, (r) => r.statut = "termine")) AS "Terminés", length(filter(rows, (r) => r.statut = "termine" AND r.aide = "seul")) AS "Seul"
FROM "40 Writeups/PortSwigger" GROUP BY sujet
```

## 🔁 À refaire seul
```dataview
TABLE sujet AS "Sujet", aide AS "Aide", date AS "Fait le"
FROM "40 Writeups/PortSwigger" WHERE statut = "termine" AND aide != "seul" SORT date ASC
```

## 🕐 Derniers labs
```dataview
TABLE sujet AS "Sujet", niveau AS "Niveau", statut AS "Statut"
FROM "40 Writeups/PortSwigger" SORT file.ctime DESC LIMIT 10
```

## 🗺️ Parcours (ordre conseillé)
### Server-side
- [ ] [[SQL injection]]
- [ ] [[Authentication vulnerabilities]]
- [ ] [[Path traversal]]
- [ ] [[OS command injection]]
- [ ] [[Business logic vulnerabilities]]
- [ ] [[Information disclosure]]
- [ ] [[Access control]]
- [ ] [[File upload vulnerabilities]]
- [ ] [[Race conditions]]
- [ ] [[SSRF]]
- [ ] [[XXE injection]]
- [ ] [[NoSQL injection]]
- [ ] [[API testing]]
- [ ] [[Web cache deception]]

### Client-side
- [ ] [[XSS]]
- [ ] [[CSRF]]
- [ ] [[CORS]]
- [ ] [[Clickjacking]]
- [ ] [[DOM-based vulnerabilities]]
- [ ] [[WebSockets]]

### Avancé
- [ ] [[Insecure deserialization]]
- [ ] [[Web LLM attacks]]
- [ ] [[GraphQL API vulnerabilities]]
- [ ] [[Server-side template injection]]
- [ ] [[Web cache poisoning]]
- [ ] [[HTTP Host header attacks]]
- [ ] [[HTTP request smuggling]]
- [ ] [[OAuth authentication]]
- [ ] [[JWT attacks]]
- [ ] [[Prototype pollution]]
