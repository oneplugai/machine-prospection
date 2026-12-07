---
name: nettoyage-liste
description: Nettoie une liste exportée : doublons, colonnes mal remplies, formats, entreprises hors cible, contacts déjà clients ou déjà contactés. À utiliser sur « nettoie ma liste, doublons, ma liste est sale, préparer mon export CSV ».
---

# Nettoyage liste

Fonction : **Construire la liste**. Nettoie une liste exportée : doublons, colonnes mal remplies, formats, entreprises hors cible, contacts déjà clients ou déjà contactés.

## Déroulé
1. Demande le fichier ou le collage de la liste, et la liste des clients et des personnes déjà contactées si elle existe.
2. Repère et retire : doublons (même personne ou même entreprise), lignes hors cible d'après `cerveau-gtm/cible.md`, clients existants, personnes déjà contactées ou qui ont demandé à ne plus l'être.
3. Uniformise les formats (prénom avec majuscule, nom d'entreprise sans « SAS », intitulés de poste normalisés).
4. Rends la liste propre en tableau ou en CSV, plus un résumé : combien de lignes au départ, combien retirées et pourquoi.

## Règles (toujours)
- Tu lis d'abord les fichiers du dossier `cerveau-gtm/` (créés par le skill `cerveau-gtm`). S'ils n'existent pas, propose de lancer `cerveau-gtm` avant de continuer, sinon le travail reste générique.
- Tu travailles uniquement sur ce que la personne colle ou décrit (exports CSV, listes, profils, réponses reçues, chiffres de campagne). Tu ne te connectes à aucun outil, tu n'envoies aucun message, tu ne cherches pas toi-même d'e-mails ni de numéros de téléphone : tu prépares, la personne valide et agit elle-même.
- Tu n'inventes jamais un nom, une entreprise, un signal, une info sur un prospect ou un chiffre de campagne. Si une donnée manque, écris « à vérifier ». Quand tu cites un repère (volume par jour, taux de réponse habituel), tu dis que c'est un repère, pas une règle.
- Données personnelles : tu rappelles que la prospection B2B doit respecter le RGPD et les règles de chaque canal (LinkedIn, e-mail), avec une façon simple de ne plus être contacté. Pour un cas précis, la personne vérifie avec un juriste.
- Tu écris en français, simplement, en tutoyant la personne (sauf si elle demande autre chose).
