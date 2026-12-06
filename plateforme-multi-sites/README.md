# Plateforme multi-sites B2B — trois sociétés, un seul admin

![Page d'accueil d'un des trois sites de la plateforme](../assets/b2b-accueil.png)

**Statut** : déployé en préproduction et en production, pas encore ouvert au public · **Depuis** : octobre 2026 · **Code** : privé (contenu client)

## Le problème

Trois sociétés d'export agroalimentaire avaient chacune un site vieillissant, mis à jour séparément, alors qu'une seule équipe répond aux demandes des trois. Trois sites, c'était trois fois la maintenance et aucune vue d'ensemble des demandes.

## La solution

Une seule application sert les trois sites, chacun avec son identité visuelle, et un administrateur commun :

- le site affiché est choisi d'après le nom de domaine de la requête ;
- catalogues de produits, catégories et certifications, partagés ou propres à chaque société ;
- ni prix ni paiement : les visiteurs envoient des demandes de devis, de sourcing et de contact, qui arrivent dans l'admin et par e-mail à l'équipe ;
- blog et newsletter avec double confirmation ;
- contenu en français, anglais et italien ;
- formulaires protégés par une chaîne de contrôles unique (taille, limitation de débit, pot de miel, validation, anti-robot).

## Architecture

```mermaid
flowchart LR
  V[Visiteur] -->|HTTPS| CF[Cloudflare]
  CF -->|tunnel| CA[Caddy]
  CA --> PX[Proxy<br/>domaine → site]
  PX --> PG[Pages<br/>Next.js]
  PG --> PL[Payload CMS]
  PL --> DB[(PostgreSQL)]
  ADM[Équipe] --> PL
  PL --> MAIL[E-mails transactionnels]
```

Stack : Next.js 16, Payload CMS 3, TypeScript, PostgreSQL, Docker, Caddy, GitHub Actions (intégration continue, publication, déploiement, migrations).

## Chiffres

- Trois sites, trois langues, un seul dépôt et une seule base de données.
- Dix étapes de spécification livrées par pull requests, déploiement compris.
- Hébergement sur un NAS derrière un tunnel, avec préproduction, production et sauvegardes.

## Ce que j'ai appris

1. **Le multi-tenant se décide au routage.** Lire le site dans l'URL réécrite plutôt que dans les en-têtes permet de mettre les pages en cache.
2. **Un client veut un guide, pas une architecture.** Le guide d'administration et la procédure de mise à jour du contenu ont compté autant que le code.
3. **Le déploiement fait partie du produit.** Migrations automatiques, environnement de préproduction et procédure de retour arrière évitent les mises en production à risque.

## Et après

Référencement et redirections depuis les anciens sites, passe de contenu avec le client, ouverture publique.
