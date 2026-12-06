# Multitool — outils du quotidien auto-hébergés

![Page d'accueil de Multitool : outils PDF, outils du quotidien et partage de fichiers](../assets/multitool-accueil.png)

**Statut** : en service · **Depuis** : novembre 2026 · **Code** : privé (pilote mon infrastructure)

## Le problème

Fusionner un PDF, convertir un fichier ou envoyer un gros document passe en général par des sites gratuits qui reçoivent le fichier sur leurs serveurs. Je voulais les mêmes services sans confier mes documents, ni ceux de mes proches, à des tiers.

## La solution

Six outils open source hébergés sur mon NAS, accessibles de partout pour moi et les personnes que j'invite :

- PDF : fusion, découpage, signature, OCR, conversion depuis Word, Excel et PowerPoint ;
- outils techniques : JSON, Base64, empreintes, QR codes ;
- images, vidéo, CSV et XML ;
- partage de fichiers par liens à durée limitée ;
- notes chiffrées dans le navigateur ;
- une page d'accueil qui regroupe le tout.

La plupart des traitements se font dans le navigateur du visiteur : le fichier ne quitte pas son ordinateur.

## Architecture

```mermaid
flowchart LR
  U[Utilisateurs invités] -->|HTTPS| CF[Cloudflare Access<br/>liste d'e-mails]
  CF -->|tunnel sortant| CD[cloudflared]
  subgraph NAS [NAS · Docker · aucun port publié]
    CD --> C[Caddy]
    C --> T[Six outils<br/>réseau interne sans Internet]
    R[Runner] -->|docker compose| T
  end
  GH[GitHub Actions<br/>démarrer / arrêter] -.-> R
```

Stack : Docker Compose, Caddy, Cloudflare Tunnel et Access, GitHub Actions.

## Chiffres

- Zéro port ouvert sur la box ou le NAS : toutes les connexions sont sortantes.
- Six outils derrière une seule liste d'accès.
- Environ 1,3 Go de mémoire pour les outils sur les 8 Go du NAS.

## Ce que j'ai appris

1. **Rien d'entrant.** Un tunnel sortant et un contrôle d'accès en amont suppriment la surface d'attaque classique de l'auto-hébergement.
2. **Isoler par défaut.** Un réseau interne sans accès à Internet empêche une image de transmettre des données à l'extérieur.
3. **Un sous-domaine par outil.** Des origines séparées dans le navigateur évitent qu'un outil lise les données d'un autre.

## Et après

Ajouter des outils au fil des besoins, et migrer vers un nom de domaine que je possède.
