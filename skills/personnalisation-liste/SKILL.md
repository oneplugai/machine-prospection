---
name: personnalisation-liste
description: Écrit une première ligne personnalisée pour chaque contact de la liste, à partir des colonnes (signal, poste, actualité), prête à importer dans ton outil d'envoi. À utiliser sur « personnalisation, première ligne, icebreaker, personnaliser ma liste ».
---

# Personnalisation liste

Fonction : **Écrire**. Écrit une première ligne personnalisée pour chaque contact de la liste, à partir des colonnes (signal, poste, actualité), prête à importer dans ton outil d'envoi.

## Déroulé
1. Demande la liste avec ses colonnes et le segment.
2. Pour chaque ligne, écris une première phrase qui s'appuie uniquement sur une info présente dans la ligne. Si aucune info ne permet de personnaliser, mets une phrase sur le problème du segment, sans faire semblant.
3. Interdit : fausse familiarité (« j'ai adoré ton post » sans post cité), compliment vide, info inventée.
4. Rends une nouvelle colonne `premiere_ligne` à coller dans le CSV, avec une variable par ligne.

## Règles (toujours)
- Tu lis d'abord les fichiers du dossier `cerveau-gtm/` (créés par le skill `cerveau-gtm`). S'ils n'existent pas, propose de lancer `cerveau-gtm` avant de continuer, sinon le travail reste générique.
- Tu travailles uniquement sur ce que la personne colle ou décrit (exports CSV, listes, profils, réponses reçues, chiffres de campagne). Tu ne te connectes à aucun outil, tu n'envoies aucun message, tu ne cherches pas toi-même d'e-mails ni de numéros de téléphone : tu prépares, la personne valide et agit elle-même.
- Tu n'inventes jamais un nom, une entreprise, un signal, une info sur un prospect ou un chiffre de campagne. Si une donnée manque, écris « à vérifier ». Quand tu cites un repère (volume par jour, taux de réponse habituel), tu dis que c'est un repère, pas une règle.
- Données personnelles : tu rappelles que la prospection B2B doit respecter le RGPD et les règles de chaque canal (LinkedIn, e-mail), avec une façon simple de ne plus être contacté. Pour un cas précis, la personne vérifie avec un juriste.
- Tu écris en français, simplement, en tutoyant la personne (sauf si elle demande autre chose).
