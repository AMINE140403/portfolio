# Courier — jeu de conduite à physique de simulation

![Courier en jeu, avec l'overlay de télémétrie : vitesse, régime, charge, glissement et température des freins roue par roue](../assets/courier-telemetrie.png)

**Statut** : phase 1 (cœur de conduite) validée le 27 novembre 2026, phase 1B (moteur et son) en cours · **Depuis** : novembre 2026 · **Code** : privé, démo sur demande

## Le problème

Les jeux de conduite accessibles à un développeur seul reposent presque tous sur les roues toutes faites du moteur de jeu : la voiture roule, mais son comportement ne vient d'aucun modèle physique vérifiable. Je voulais l'inverse : une voiture dont chaque réaction s'explique par une formule publiée et se mesure.

## La solution

Un jeu solo sur PC où le joueur est un coursier qui possède, entretient et règle sa voiture. Le cœur du projet est un moteur physique écrit en C#, indépendant d'Unity :

- carrosserie, modèle de masse, suspension, pneus, patinage des roues ;
- transmission : embrayage de démarrage, boîte automatique avec marche arrière, antipatinage, turbo, frein moteur, différentiels ;
- direction sensible à la vitesse, géométrie d'Ackermann ;
- freinage de la pédale à la plaquette, ABS, frein à main, échauffement des disques et du liquide ;
- aérodynamique (traînée, portance par essieu, force latérale) et refroidissement moteur.

Dans Unity, la voiture est un corps rigide déplacé par les forces du cœur physique, avec un rayon par roue. Un overlay de télémétrie affiche en direct vitesse, rapport, régime, charge par roue, glissement, efforts aux pneus et température des disques, et les enregistre en CSV.

## Architecture

```mermaid
flowchart LR
  SIM[Simulateur de référence<br/>navigateur] -->|exports JSON| DATA[Paramètres voiture<br/>263 paramètres]
  DATA --> CORE[Vehicle.Core<br/>physique headless, C#]
  CORE --> UNITY[Voiture dans Unity<br/>Rigidbody + raycasts]
  CORE --> SUITE[Suite de bancs d'essai<br/>CLI .NET, sans Unity]
  UNITY --> TELE[Télémétrie<br/>overlay + CSV]
  SIM -. comparaison .-> SUITE
```

Stack : Unity 6, URP, C#, nouveau système d'entrées, .NET 9 pour l'outil en ligne de commande. Développé sur Windows et sur Mac.

## Chiffres

- 214 tests automatisés (173 EditMode, 41 PlayMode), console sans erreur à chaque validation.
- Écart au simulateur de référence de l'ordre de 1e-7 sur les scénarios de roulage, de transmission, de direction, de freinage, d'aérodynamique et de refroidissement.
- Suite de bancs d'essai (accélération, vitesse maximale, 100–0, skidpad, rangée de bosses, 12 freinages successifs, croisière) : 0,3 s par exécution.
- Voiture identique à la simulation headless à 3 % près, résultat reproductible au bit près quelle que soit la fréquence d'images.
- 263 paramètres documentés dans une « bible physique » ; 140 décisions d'architecture tracées et datées.

## Ce que j'ai appris

1. **Séparer la physique du moteur de jeu.** Un cœur qui tourne sans Unity se teste en millisecondes et se compare à une référence ; c'est ce qui rend le projet vérifiable.
2. **Une référence unique tranche les débats.** Quand le plan et le simulateur divergent, le simulateur gagne et le plan est corrigé ; on ne retouche jamais un paramètre pour masquer un écart.
3. **Un plan de développement doit être sans ambiguïté.** Tâches, critères d'acceptation et règles de travail explicites : c'est de la gestion de projet appliquée au développement.

## Et après

Phase 1B : moteur thermique décrit physiquement, passage au banc pour produire les cartographies, turbo, module sonore, pièces et kits. Ensuite : un pâté de maisons en ville, la police, les contrats de livraison.

## Crédits

Modèle de la voiture : [« Phoenix 455 '71 – Low poly model »](https://sketchfab.com/3d-models/phoenix-455-71-low-poly-model-955edc733c6d44fabc0ad7c246a15896) par [Daniel Zhabotinsky](https://sketchfab.com/DanielZhabotinsky), sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
