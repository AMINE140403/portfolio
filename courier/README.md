# Courier — jeu de conduite à physique de simulation

![Courier en jeu, avec l'overlay de télémétrie : vitesse, régime, charge, glissement et température des freins roue par roue](../assets/courier-telemetrie.png)

**Statut** : phase 1 (cœur de conduite) validée le 27 novembre 2026, phase 1B (moteur et son) validée le 5 décembre, phase 2 (dégâts) en cours · **Depuis** : novembre 2026 · **Code** : privé, démo sur demande

## Le problème

Les jeux de conduite accessibles à un développeur seul reposent presque tous sur les roues toutes faites du moteur de jeu : la voiture roule, mais son comportement ne vient d'aucun modèle physique vérifiable. Je voulais l'inverse : une voiture dont chaque réaction s'explique par une formule publiée et se mesure.

## La solution

Un jeu solo sur PC où le joueur est un coursier qui possède, entretient et règle sa voiture. Le cœur du projet est un moteur physique écrit en C#, indépendant d'Unity :

- carrosserie, modèle de masse, suspension, pneus qui épousent la route (bosses, trottoirs), patinage des roues ;
- transmission : volant moteur, embrayage de démarrage, boîte automatique avec marche arrière, antipatinage, turbo, frein moteur, différentiels ;
- direction sensible à la vitesse, géométrie d'Ackermann, contrôle de stabilité (ESP) ;
- freinage de la pédale à la plaquette, ABS, frein à main, échauffement des disques et du liquide ;
- aérodynamique (traînée, portance par essieu, force latérale) et refroidissement moteur.

Dans Unity, la voiture est un corps rigide déplacé par les forces du cœur physique ; chaque pneu touche le sol par une enveloppe de 70 rayons. Un overlay de télémétrie affiche en direct vitesse, rapport, régime, charge par roue, glissement, efforts aux pneus et température des disques, et les enregistre en CSV.

### Le moteur et son bruit (phase 1B)

Le moteur n'est plus une courbe de couple : c'est une description physique (cylindrée, alésage, course, arbres à cames, admission, échappement, turbo) simulée par [engine-sim](https://github.com/ange-yaghi/engine-sim), intégré comme plugin natif. Un banc d'essai virtuel produit la cartographie que la voiture utilise, et la même simulation fait entendre le moteur en direct : échappement, admission, sifflement du turbo et soupape de décharge.

Les pièces sont des données : collecteur, corps de papillon, échappement sport, collecteurs tubulaires, arbres à cames, pistons, turbo, et trois kits. Monter une pièce relance le banc en arrière-plan ; l'écran du banc (F3) superpose la courbe avant et après et rejoue la montée en régime.

![Écran du banc moteur : kit Stage 2 monté, couple de 300 à 327 N·m et puissance de 165 à 191 kW, courbes avant et après superposées](../assets/courier-dyno.png)

### Dégâts et réglages (phase 2, en cours)

Chaque choc nomme la partie touchée (pare-chocs, coins, portières, plancher), se fait entendre et abîme la cargaison. Les dégâts mécaniques suivent le simulateur : parallélisme faussé, perte d'adhérence, crevaison, radiateur percé puis surchauffe. Un choc violent sur un coin arrache la roue, d'après les crash-tests à faible recouvrement.

![Après un choc à 50 km/h contre une barrière : la roue avant gauche est arrachée et roule seule, sa charge tombe à 0 N et la cargaison à 0 %](../assets/courier-degats.png)

Pour tester, la piste d'essai a des obstacles (ralentisseurs, coussins berlinois, trottoirs, tremplin, zone de drift) et un panneau de contrôle (F5) qui règle, pendant que la voiture roule, les aides à la conduite, le revêtement, le jour ou la nuit et les réglages de garage du simulateur (suspension, freins, pneus, aérodynamique, masse, transmission).

![Panneau de contrôle ouvert à 100 km/h : antipatinage, ESP, ABS et direction sensible à la vitesse](../assets/courier-panneau.png)

## Architecture

```mermaid
flowchart LR
  SIM[Simulateur de référence<br/>navigateur] -->|exports JSON| DATA[Paramètres voiture<br/>300 paramètres]
  DATA --> CORE[Vehicle.Core<br/>physique headless, C#]
  ES[engine-sim<br/>plugin natif] -->|banc d'essai| MAP[Cartographie moteur]
  MAP --> CORE
  CORE --> UNITY[Voiture dans Unity<br/>Rigidbody + raycasts]
  ES -->|son en direct| UNITY
  CORE --> SUITE[Suite de bancs d'essai<br/>CLI .NET, sans Unity]
  UNITY --> TELE[Télémétrie<br/>overlay + CSV]
  UNITY --> DMG[Chocs et dégâts]
  SIM -. comparaison .-> SUITE
```

Stack : Unity 6, URP, C#, nouveau système d'entrées, C++ pour le plugin moteur, .NET 9 pour l'outil en ligne de commande. Développé sur Windows et sur Mac.

## Chiffres

- 358 tests automatisés passés à la validation de la phase 1B (310 EditMode, 48 PlayMode), console sans erreur.
- Écart au simulateur de référence de l'ordre de 1e-7 sur les scénarios de roulage, de transmission, de direction, de freinage, d'aérodynamique et de refroidissement.
- Suite de bancs d'essai (accélération, vitesse maximale, 100–0, skidpad, rangée de bosses, 12 freinages successifs, croisière) : 0,3 s par exécution.
- Cartographie d'un moteur produite en 15 à 18 s sur plusieurs cœurs, pour un budget de 30 s.
- Kit Stage 2 : +9 % de couple et +16 % de puissance mesurés au banc ; chaque pièce moteur change la courbe d'au moins 1 %.
- 300 paramètres documentés dans une « bible physique » ; 215 décisions d'architecture tracées et datées.

## Ce que j'ai appris

1. **Séparer la physique du moteur de jeu.** Un cœur qui tourne sans Unity se teste en millisecondes et se compare à une référence ; c'est ce qui rend le projet vérifiable.
2. **Une référence unique tranche les débats.** Quand le plan et le simulateur divergent, le simulateur gagne et le plan est corrigé ; on ne retouche jamais un paramètre pour masquer un écart.
3. **Le son se mesure aussi.** « La pièce change le son » est devenu un test : la forme du spectre par tiers d'octave doit bouger d'au moins 1 dB.
4. **Un plan de développement doit être sans ambiguïté.** Tâches, critères d'acceptation et règles de travail explicites : c'est de la gestion de projet appliquée au développement.

## Et après

Fin de la phase 2 : déformation visuelle de la carrosserie calculée sur le GPU, pièces qui se détachent (pare-chocs, capot, portières, rétroviseurs), phares qui cassent ; trois onglets restent au panneau de contrôle. Ensuite : un pâté de maisons en ville, la police, les contrats de livraison.

## Crédits

- Modèle de la voiture : [« Phoenix 455 '71 – Low poly model »](https://sketchfab.com/3d-models/phoenix-455-71-low-poly-model-955edc733c6d44fabc0ad7c246a15896) par [Daniel Zhabotinsky](https://sketchfab.com/DanielZhabotinsky), sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Simulation du moteur et de son son : [engine-sim](https://github.com/ange-yaghi/engine-sim) par Ange Yaghi, sous licence MIT.
