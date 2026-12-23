# Prospection avec Firecrawl et Claude, sans coder

**In English:** a Claude skill that finds French small businesses hiring a salesperson right now. It reads live job posts with Firecrawl, checks each company's size in the French public company registry, flags companies that do not want their registry data used for prospecting, and confirms the job is still open. No code needed. A real run, with its credit cost, is in [exemple-resultat.md](exemple-resultat.md).

---

Une PME qui recrute un commercial veut plus de clients. Cette compétence pour Claude la repère, vérifie sa taille et contrôle que l'offre est encore ouverte.

## Ce qu'il te faut

- Un compte Claude
- Un compte [Firecrawl](https://firecrawl.link/julien-fontaine) (lien partenaire), branché dans Claude depuis le menu des connecteurs

Le lien Firecrawl est un lien partenaire : si tu t'abonnes, je touche une commission, sans surcoût pour toi. Tu peux aussi passer par [firecrawl.dev](https://www.firecrawl.dev).

## Installation

1. Télécharge ce dépôt : bouton vert **Code**, puis **Download ZIP**.
2. Compresse le dossier `entreprises-qui-recrutent` en fichier ZIP.
3. Ajoute ce fichier dans Claude, dans les réglages, rubrique des compétences (Skills).

## Utilisation

Écris à Claude :

> Trouve les PME de 10 à 99 salariés qui recrutent un commercial autour de Lyon cette semaine.

Tu reçois un tableau : entreprise, ville, taille, poste, date de l'offre et lien. Et, à part, ce qu'il reste à vérifier à la main.

## Si Claude ne trouve pas les offres d'emploi

La recherche d'offres n'est peut-être pas incluse dans ton connecteur Firecrawl. Dans Claude, ajoute un connecteur personnalisé avec cette adresse, puis relance ta demande :

`https://mcp.firecrawl.dev/v2/mcp-oauth`

## Ce que ça coûte

Compte environ 80 crédits Firecrawl pour lire 40 offres et contrôler 17 entreprises. [Voir le détail d'un vrai passage](exemple-resultat.md).

## Limites

- Le registre donne l'effectif d'une année passée, pas celui d'aujourd'hui.
- Certaines entreprises restent introuvables sous leur nom commercial.
- Certaines entreprises refusent que leurs données du registre servent à la prospection. La compétence les signale : ne prends pas le nom du dirigeant dans le registre.
- La compétence n'envoie aucun message et ne cherche aucun email.

## Qui je suis

Julien Fontaine. Depuis 2020, j'ai accompagné plus de 450 entreprises dans leur prospection. J'installe des systèmes de prospection sur signaux avec [Rowcket](https://www.rowcket.com).

Licence MIT.
