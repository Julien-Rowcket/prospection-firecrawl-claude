---
name: entreprises-qui-recrutent
description: Trouver des PME françaises qui recrutent un commercial en ce moment, avec Firecrawl, puis vérifier leur taille au registre officiel. À utiliser pour une demande du type « trouve les PME de ma région qui recrutent un commercial ».
---

# Entreprises qui recrutent un commercial

Une PME qui recrute un commercial veut plus de clients. C'est un bon moment pour la contacter.
Résultat attendu : une liste courte, datée et vérifiée. Dix lignes sûres valent mieux que cent douteuses.

## Ce qu'il faut

- Le connecteur Firecrawl activé dans Claude, avec l'outil `jobs_search`.
- Trois réponses de l'utilisateur : la zone, la taille d'entreprise, le nombre de lignes voulu. S'il ne précise pas : France, 10 à 99 salariés, 10 lignes.

## Étape 1 : chercher les offres

Appeler `jobs_search` avec :

- `query` : des intitulés de poste seuls, séparés par `OR`. Exemple : `technico-commercial OR attaché commercial OR commercial terrain`
- `location` : la zone, suivie du pays. Exemple : `Lyon, France`
- `posted_within_days` : 7
- `group_by` : `employer`
- `limit` : 40
- `max_credits` : 100

Si `jobs_search` n'est pas disponible, s'arrêter et le dire à l'utilisateur. Lui proposer d'ajouter Firecrawl comme connecteur personnalisé avec l'adresse `https://mcp.firecrawl.dev/v2/mcp-oauth`, puis de relancer sa demande. Ne pas remplacer cette étape par une recherche web : les dates et les doublons ne seraient plus contrôlés.

Ne jamais ajouter « B2B », un secteur ou une compétence dans `query`. Les mots sont comparés un par un au titre de l'offre, et un mot de trop vide la liste.

## Étape 2 : écarter sans dépenser

Retirer les cabinets de recrutement, l'intérim, les sites d'emploi affichés comme employeur, les grands groupes connus et les organismes publics.

## Étape 3 : vérifier la taille au registre

Pour chaque entreprise restante, appeler `firecrawl_scrape` sur l'API publique de l'État (1 crédit) :

`https://recherche-entreprises.api.gouv.fr/search?q=NOM&per_page=2&minimal=true&etat_administratif=A`

Garder `minimal=true` : sans lui, la réponse est plusieurs fois plus longue.

Lire `tranche_effectif_salarie` :

| Code | Salariés |
|---|---|
| 00, 01, 02, 03 | 0 à 9 |
| 11 | 10 à 19 |
| 12 | 20 à 49 |
| 21 | 50 à 99 |
| 22 | 100 à 199 |
| 31 et plus | 200 et plus |
| NN | inconnu |

Puis appliquer ces règles :

- `categorie_entreprise` vaut `ETI` ou `GE` : l'entreprise appartient à un groupe plus grand. L'écarter, même si l'effectif paraît petit.
- `opposition_diffusion_commerciale` vaut `true` : l'entreprise refuse que ses données du registre servent à la prospection. La garder, avec la mention « contact à trouver hors du registre ». Ne jamais donner le nom de son dirigeant à partir du registre.
- Nom introuvable, ou plusieurs sociétés du même nom : chercher le numéro SIREN dans les mentions légales de son site, puis relancer avec `q=SIREN`. Toujours rien : la classer « à vérifier à la main ». Ne jamais deviner.

## Étape 4 : vérifier l'offre et sa date

Pour les entreprises gardées, appeler `jobs_search` avec `urls` (10 liens au maximum), en prenant le lien de l'employeur (`apply_url`) quand il existe.

- `status` doit valoir `open`.
- Garder la date donnée par l'employeur. Celle d'un agrégateur peut être plus récente que la vraie.

## Étape 5 : présenter

1. Un tableau : entreprise, ville, salariés, poste recherché, date de l'offre, lien, et la mention « contact à trouver hors du registre » s'il y a lieu.
2. La liste « à vérifier à la main », avec la raison.
3. Une ligne de bilan : offres lues, entreprises contrôlées, entreprises gardées, crédits dépensés.

Ne pas chercher de nom ni d'email à cette étape. Ne rien envoyer à personne.
