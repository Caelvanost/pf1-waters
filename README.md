# PF1 Waters

Module autonome de gestion des milieux aquatiques dans Foundry Virtual Tabletop, pour Pathfinder 1re édition. Initialement développé pour Skull & Shackles, il sépare la géométrie des volumes d'eau de leur représentation graphique, de la perception et des règles de combat.

Version fonctionnelle actuelle : **1.6.1** (voir [CHANGELOG](CHANGELOG.md) et [état vérifié](docs/STATUS.md)). Le module est en développement actif ; certaines fonctionnalités nécessitent encore un essai dans Foundry.

## Compatibilité et installation

- Foundry VTT **v13**, système **PF1 v11.11** cible (manifeste : minimum PF1 11.0, vérifié 11.11). Ne pas assimiler les métadonnées de compatibilité à une validation exhaustive.
- Levels, Wall Height, Better Roofs et les autres modules du projet sont facultatifs. Pas de dépendance npm.
- Dans Foundry > Modules complémentaires > Installer un module, utiliser le manifeste :
  https://raw.githubusercontent.com/Caelvanost/pf1-waters/main/module.json
- Activer PF1 Waters dans le monde PF1, puis recharger le client. Les versions et ZIP sont disponibles sur https://github.com/Caelvanost/pf1-waters/releases.
- Avant une mise à jour, sauvegarder le monde avec les outils Foundry ; tester sur une copie si les scènes sont importantes.

## Mise en route (MJ)

1. Ouvrir le bouton principal Corps d'eau. Créer un corps d'eau, nommer celui-ci, définir l'élévation commune de surface, la clarté et l'agitation (DD de Natation).
2. Dans la couche Regions, tracer les volumes physiques et les associer au corps d'eau. Chaque région conserve sa forme et son fond local ; un fond absent signifie profondeur non bornée. Plusieurs régions peuvent partager une même surface.
3. Facultatif : associer des tuiles/dessins de surface, régler le PNG des remous et les limites visuelles. Les éléments visuels ne créent jamais de volume physique.
4. Dans la liste des corps d'eau, utiliser Modifier ou Configurer profondeur de lumière. L'éclairage natif utilise au maximum quatre tranches auxiliaires par région physique. Les seuils automatiques suivent la clarté ; les seuils personnalisés sont exprimés en profondeur positive sous la surface.
5. En combat, régler éventuellement la flottabilité du token. L'automatisme par défaut lit l'encombrement natif de l'acteur. Les cartes de Natation sont proposées aux nageurs sans vitesse de nage et sans appui au fond. Le joueur clique pour lancer le jet.
6. La barre d'air additionnelle apparaît pour les tokens entièrement immergés qui ont besoin de respirer ; elle est réservée au MJ et aux propriétaires. Le décompte automatique n'a lieu qu'en combat. À zéro, un test de Constitution est proposé ; la mort requiert une confirmation du MJ.

Le correctif de la fenêtre Modifier en 1.6.1 est couvert par des tests simulés, mais son fonctionnement réel reste à vérifier. Voir [problèmes connus](docs/KNOWN_ISSUES.md).

## Fonctionnalités

| Domaine | Comportement |
|---|---|
| Eau | Registre par scène, surface commune et bathymétrie locale |
| Mouvement | Immersion physique, état natif Nager, marche au fond, exception waterwalk |
| Rendu | Surfaces liées, remous PNG facultatifs, visibilité et superposition des tokens |
| Perception | Portée sous-marine par clarté, distance 3D, vision native et exploration non persistante en plongée |
| Lumière | Atténuation exponentielle, régions natives de 25/50/75/100 %, profondeur configurable |
| Combat | DD 0/10/15/20 ou personnalisé, carte native PF1 de Natation, flottabilité progressive en fin de tour |
| Apnée | Réserve 2 × Constitution effective, coût supplémentaire des actions identifiées, tests et noyade progressive |
| Intégrations | API publique de géométrie/vision et flags pour scripts d'objets |

Les différences entre flottabilités extrêmes et ordinaires, certaines actions et l'intégration de noyade ne sont pas exhaustivement automatisées. [ROADMAP](docs/ROADMAP.md) et [KNOWN_ISSUES](docs/KNOWN_ISSUES.md) détaillent ces limites.

## Développement

Le code est en modules JavaScript ESM natifs, sans compilation. Utiliser Node.js récent prenant en charge node:test et les modules .mjs :
```sh
git clone https://github.com/Caelvanost/pf1-waters.git
cd pf1-waters
for script in scripts/*.mjs; do node --check "$script" || exit 1; done
node --test tests/*.test.mjs
```
Le workflow GitHub Actions contrôle et construit un ZIP Foundry à partir du manifeste et des fichiers d'exécution. Voir [guide de développement](docs/DEVELOPMENT.md) et [tests](docs/TESTING.md).

## Documentation et reprise

Commencer par [AGENTS.md](AGENTS.md), puis [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md) et [INDEX](docs/INDEX.md). Pour les macros et flags, consulter [ARCHITECTURE](docs/ARCHITECTURE.md) et [MEMORY](docs/MEMORY.md).

L'[ancien README intégral](docs/HISTORICAL_README.md) est préservé à titre historique ; certaines affirmations sont obsolètes et ne font pas autorité. Les versions précédentes sont conservées dans [CHANGELOG.md](CHANGELOG.md).

Code maintenu par les auteurs déclarés dans [module.json](module.json). Aucun fichier de licence explicite n'a été trouvé lors de l'audit ; ne pas déduire une licence de la visibilité publique du dépôt. Anomalies : https://github.com/Caelvanost/pf1-waters/issues.
