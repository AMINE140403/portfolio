# Plateforme multi-sites B2B — trois sociétés, un seul admin

| Sahel | SAGES |
| --- | --- |
| ![Page d'accueil du site Sahel : maison de négoce, bleu marine et orange](../assets/b2b-accueil.png) | ![Page d'accueil du site SAGES : dattes et huile d'olive, vert et doré, photo de ses emballages](../assets/b2b-sages-accueil.png) |

Même code, même admin : chaque société garde son logo, ses couleurs, ses polices et son menu.

**Statut** : en ligne sur un domaine de démonstration (préproduction et production), pas encore lancé publiquement · **Depuis** : octobre 2026 · **Code** : privé (contenu client)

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

![Fiche produit SAGES : galerie, fiche technique avec code SH, ajout à la demande de devis, saison de récolte et certifications](../assets/b2b-sages-produit.png)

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
- Neuf des onze étapes de la spécification livrées, déploiement compris, en 22 pull requests ; le référencement est volontairement reporté au lancement public.
- Hébergement sur un NAS derrière un tunnel, avec préproduction, production et sauvegardes ; mise hors ligne ou en ligne de chaque environnement par un workflow GitHub Actions.

## Ce que j'ai appris

1. **Le multi-tenant se décide au routage.** Lire le site dans l'URL réécrite plutôt que dans les en-têtes permet de mettre les pages en cache.
2. **Un client veut un guide, pas une architecture.** Le guide d'administration et la procédure de mise à jour du contenu ont compté autant que le code.
3. **Le déploiement fait partie du produit.** Migrations automatiques, environnement de préproduction et procédure de retour arrière évitent les mises en production à risque.

## Et après

Passe de contenu avec le client (les textes d'Alyssa manquent encore), puis référencement, redirections depuis les anciens sites, passage aux vrais noms de domaine et ouverture publique.
