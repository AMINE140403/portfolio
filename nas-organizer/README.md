# nas-organizer — trier les fichiers d'un NAS d'après leur contenu

![Page des doublons de nas-organizer : groupes de fichiers identiques et copie suggérée à conserver](../assets/nas-doublons.png)

**Statut** : en service sur mon NAS, en lecture seule ; tri par un modèle local en conception · **Depuis** : octobre 2026 · **Code** : privé, démo sur demande

## Le problème

Un NAS familial accumule des années de fichiers aux noms inutilisables (`scan_0042.pdf`, `IMG_1234 (2).jpg`), des doublons et des dossiers en désordre. Les outils de tri existants se fient au nom ou à l'extension, donc se trompent.

## La solution

Une application web livrée en image Docker (processeurs amd64 et arm64) qui identifie chaque fichier par son **contenu** :

- **usage disque** : place occupée par dossier et par type, fichiers les plus gros et les plus anciens ;
- **doublons** : groupes de fichiers au contenu identique, avec la copie à garder suggérée ;
- **contenu réel** : vrai type du fichier, dates EXIF et métadonnées, texte des PDF et documents bureautiques ;
- **prévisualisation du tri** : où irait chaque fichier selon des règles configurables, quels documents seraient renommés (`2025-03-14_facture.pdf`), ce qui attendrait une décision humaine ;
- **expéditeurs** : les entreprises repérées dans les courriers (domaines, numéros SIREN/SIRET vérifiés), à confirmer une fois pour qu'elles apparaissent dans les nouveaux noms.

L'application ne déplace, ne renomme et ne supprime encore rien : elle montre d'abord ce qu'elle ferait.

![Page de prévisualisation du tri : fichiers à déplacer, à mettre de côté ou en doublon, regroupés par dossier de destination et par règle](../assets/nas-apercu-tri.png)

### Changement de cap : un modèle local décide du rangement

Le premier aperçu sur mon NAS a montré les limites des règles par mots-clés : un contrat ou un billet de train qui mentionne « facture » finit rangé comme une facture. Le rangement sera donc décidé par un modèle de langage qui tourne en local (Ollama, sur mon Mac) : l'application lui envoie un résumé de chaque dossier, il répond à partir d'une liste fixe de dossiers de premier niveau (laisser, déplacer en entier, répartir), et la page de prévisualisation montre son plan pour approbation. Aucun fichier ne quitte la maison. La conception et les prompts sont écrits ; le code est la prochaine étape.

## Architecture

```mermaid
flowchart LR
  CFG[config.yml] --> MAIN[Programme principal]
  MAIN --> RUN[Runner<br/>un scan à la fois]
  MAIN --> WEB[Interface web]
  RUN --> SCAN[Parcours des dossiers]
  RUN --> CONT[Contenu<br/>type réel, dates, texte]
  RUN --> DUP[Doublons<br/>empreintes]
  SCAN --> DB[(Index SQLite)]
  CONT --> DB
  DUP --> DB
  WEB --> DB
```

Stack : Go, SQLite, Poppler pour le texte des PDF, Docker Buildx, GitHub Actions (formatage, `go vet`, tests, construction de l'image pour les deux architectures).

## Chiffres

- Doublons détectés en trois passes : même taille, puis 64 premiers Ko, puis SHA-256 complet.
- Premier scan du NAS réel : 374 664 fichiers indexés.
- Cinq jalons livrés (scanner, doublons, contenu, prévisualisation du tri, expéditeurs), chacun par pull request relue ; six autres planifiés.
- Filtrage du bruit sur les expéditeurs : de 266 à 127 candidats sur une copie de l'index réel.

## Ce que j'ai appris

1. **Lecture seule d'abord.** Sur les fichiers de quelqu'un, on gagne la confiance en montrant le plan avant d'agir ; le déplacement réel vient après, avec journal et annulation.
2. **Le nom d'un fichier ne prouve rien.** Type réel, métadonnées et texte donnent une réponse fiable ; le nom ne fait que confirmer.
3. **Documenter pour reprendre.** Avancement, décisions et architecture à jour permettent de reprendre le projet sur une autre machine en quelques minutes.

## Et après

Le plan rédigé par le modèle local, puis le tri réel du plan approuvé (copie, vérification de l'empreinte, puis suppression), journal des déplacements avec annulation, suppression des doublons sur approbation, OCR des documents scannés.
