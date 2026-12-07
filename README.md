# Machine de prospection : ton ingénieur GTM dans Claude (19 skills)

**Trouver les bonnes entreprises, nettoyer la liste, savoir qui contacter en premier, écrire la séquence, ne pas finir en spam, trier les réponses, suivre les chiffres. C'est le métier d'un ingénieur GTM (go-to-market). Et le plus souvent, c'est toi qui le fais, à la main, dans dix onglets.**

Ce pack gratuit de **19 skills Claude en français** te donne la machine complète : des agents pour **cibler**, **construire la liste**, **écrire**, **rester délivrable et dans les règles**, **traiter les réponses** et **piloter**, un **cerveau commun** qui connaît ta cible et ton offre, et un **chef** qui fait tourner la chaîne.

## Le cerveau et le chef

| Skill | Ce qu'il fait |
|---|---|
| `cerveau-gtm` | 5 fichiers (cible, signaux, offre, preuves, apprentissages) que tous les agents lisent |
| `chef-gtm` | Reçoit ta demande et fait tourner la chaîne dans le bon ordre |

## Les agents

| Fonction | Agent | Rôle |
|---|---|---|
| Cibler | `sources-de-comptes` | Dit où trouver les entreprises qui correspondent à ton client idéal, selon ta cible |
| Cibler | `requetes-recherche` | Écrit les filtres et les requêtes de recherche prêts à coller |
| Cibler | `veille-signaux` | Routine de la semaine |
| Construire la liste | `nettoyage-liste` | Nettoie une liste exportée |
| Construire la liste | `enrichissement` | Dit quelles colonnes il manque pour bien prospecter, comment les compléter et avec quel type d'outil, sans les chercher à ta place |
| Construire la liste | `scoring-leads` | Note chaque ligne de la liste sur 100 |
| Construire la liste | `segments` | Découpe ta liste en segments qui recevront chacun un message différent |
| Écrire | `sequence-multicanal` | Écrit une séquence complète de 5 à 7 étapes sur LinkedIn et par e-mail pour un segment |
| Écrire | `personnalisation-liste` | Écrit une première ligne personnalisée pour chaque contact de la liste, à partir des colonnes (signal, poste, actualité), prête à importer dans ton outil d'envoi |
| Écrire | `objets-email` | Propose des objets d'e-mail courts et honnêtes pour une séquence, et les classe |
| Écrire | `variantes-ab` | Prépare un test A/B propre sur une séquence |
| Délivrabilité et règles | `delivrabilite` | Checklist pour que tes e-mails de prospection arrivent en boîte de réception |
| Délivrabilité et règles | `regles-prospection` | Vérifie qu'une campagne respecte les règles de base |
| Réponses | `tri-reponses` | Trie les réponses reçues (intéressé, pas maintenant, pas la bonne personne, absent, refus, désinscription) et prépare un brouillon pour chacune |
| Piloter | `tableau-campagnes` | Fait le tableau de bord de tes campagnes |
| Piloter | `diagnostic-campagne` | Trouve pourquoi une campagne ne répond pas |
| Piloter | `plan-de-la-semaine` | Planifie la semaine de prospection |

**Claude prépare, tu envoies.** Aucun agent ne se connecte à LinkedIn, à ta boîte mail ou à ton CRM, ne cherche d'e-mails ou de téléphones à ta place, ni n'envoie de message. Tu colles tes exports et tes réponses, Claude trie, note et écrit, tu valides et tu envoies avec tes outils.

---

## Ce qu'il te faut

- **Claude** (application Claude ou Claude Code).
- Une liste de départ (export CSV de LinkedIn, d'un annuaire ou de ton CRM), ou rien du tout : l'agent `sources-de-comptes` te dit où la trouver.

## L'installer

### Le plus simple : demande à Claude

Colle ce lien dans Claude Code et écris : « Installe ces skills pour moi »
```
https://github.com/oneplugai/machine-prospection
```

### Claude Code, en plugin

```bash
claude plugin marketplace add oneplugai/machine-prospection
claude plugin install machine-prospection@oneplugai-prospection
```
Puis ouvre une nouvelle session Claude Code.

### Application Claude

Télécharge le dossier d'un skill (par exemple `skills/cerveau-gtm`), compresse-le en .zip et ajoute-le dans Réglages, Capacités, Skills. Commence par `cerveau-gtm` et `chef-gtm`.

## Par où commencer

1. « Construis mon cerveau GTM. » (10 minutes de questions, une seule fois)
2. « Où trouver mes prospects ? » puis « Écris-moi la requête Sales Navigator. »
3. Colle ton export : « Nettoie cette liste, note-la et découpe-la en segments. »
4. « Écris la séquence LinkedIn et e-mail du segment A, avec une première ligne par contact. »
5. Avant d'envoyer : « Vérifie ma délivrabilité et les règles. »
6. Quand les réponses arrivent : « Trie mes réponses. » Le vendredi : « Fais le tableau de mes campagnes. »

## Information Importante

- Plus ton cerveau est précis (vraie cible, vraie offre, vraies preuves), meilleur est le travail.
- Claude ne voit que ce que tu colles : il ne se connecte à aucun outil et n'envoie rien.
- Les volumes et les taux cités sont des repères, pas des règles : tes chiffres décident.
- Respecte le RGPD, les règles de LinkedIn et des fournisseurs d'e-mail, et retire tout de suite ceux qui ne veulent plus être contactés. Aucun résultat n'est garanti.

## Licence

MIT. Fait par [OnePlugAI](https://oneplugai.com).
