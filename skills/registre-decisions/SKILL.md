---
name: registre-decisions
description: "Consigner une décision de projet ou d'entreprise dans un registre traçable : contexte, options, décision, qui l'a validée, ce qu'elle remplace. À utiliser quand une décision est annoncée, qu'un chiffre de référence change, ou pour lister les décisions prises en fin de réunion."
---

# Registre de décisions

Inspiré des ADR (Architecture Decision Records), adapté aux décisions d'entreprise.

## Quand l'utiliser

- L'utilisateur annonce une décision : « on a décidé », « c'est validé », « on retient », « cela remplace la version précédente ».
- Un chiffre de référence change : capital, budget, date, version du business plan, fournisseur retenu.
- En fin de réunion : « liste les décisions prises ».

## Règle d'or

Une décision n'est au statut « Validée » que si un **décideur nommé** l'a validée. Une hypothèse ou une option explorée va dans « Hypothèses ouvertes ». Ne jamais déduire une validation : la demander.

## Format d'une entrée

```
DEC-<ENTITÉ>-<AAAA>-<NNN>  |  Statut : Proposée / Validée / Remplacée par DEC-…
Date : JJ/MM/AAAA
Objet : une ligne
Contexte : pourquoi la décision se pose (3 à 5 lignes)
Options étudiées : A / B / C, avec l'argument décisif de chacune
Décision : ce qui est retenu, chiffré si possible
Validée par : nom, mode (oral, mail, PV), date
Remplace : DEC-… (le cas échéant)
Conséquences : budget, capital, calendrier, contrats
Actions : qui / quoi / échéance
Points de vigilance : risques non traités
```

## Procédure

1. Chercher si la décision remplace une entrée existante. Si oui, passer l'ancienne à « Remplacée par », sans l'effacer.
2. Rédiger l'entrée, factuelle et chiffrée.
3. **Contrôler la cohérence** : recalculer les chiffres dérivés et préciser leur base. Exemple : « 5 % du chiffre d'affaires » et « 5 % de la marge » ne veulent pas dire la même chose. Signaler tout écart avant d'enregistrer.
4. Signaler en une ou deux lignes un risque non traité.
5. Lister les documents à mettre à jour si un chiffre clé change.

## Livrable

- Par défaut : l'entrée dans la réponse, prête à copier.
- Si un registre existe, y ajouter l'entrée.
- Sinon, proposer un tableau : une ligne par décision, une colonne par champ.
