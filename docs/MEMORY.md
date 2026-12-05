# Mémoire persistante — connaissances durables

Sources : échanges visibles du projet Skull & Shackles, historique Git et code au 24/11/2026, audit du 06/12/2026. Ne pas confondre une observation en instance réelle, une décision et un test simulé. Voir [DECISIONS](DECISIONS.md) pour les choix datés et [REQUIREMENTS](REQUIREMENTS.md) pour l'attendu.

## Origine et préférences

PF1 Waters est né de la volonté d'isoler la gestion des corps d'eau du module de campagne Skull & Shackles. Le projet utilise exclusivement Pathfinder 1re édition et Foundry VTT 13/PF1 11.11. Le propriétaire développe aussi pf1-automation-engine, pf1-skull-and-shackles, pf1-settlements et pf1-firearms-and-reload sous le compte GitHub Caelvanost. Ne pas modifier ces autres dépôts sans demande. Une intégration par API/flags est préférable à une dépendance obligatoire.

Le MJ veut une expérience native, simple à lire et à maintenir : une seule entrée principale de la barre d'outils inspirée de Levels, des corps d'eau listés directement, des réglages par corps d'eau, des profondeurs alignées aux cases Pathfinder, des cartes de chat cliquables (pas de jet sans intervention) et des états sans préfixe PF1 Waters. Anglais par défaut si la langue n'est pas le français. Scripts complets à copier-coller, releases installables et nettoyage uniquement des branches devenues inutiles. Les préférences sont inscrites dans [AGENTS](../AGENTS.md).

## Séparer les domaines, ne pas réintroduire d'anciens couplages

- Un corps d'eau logique appartient à une scène et partage son niveau de surface, sa clarté, ses seuils lumineux et son DD de Natation. Les Regions physiques portent la bathymétrie, les Tiles/Drawings sont de l'art visuel. Une région d'éclairage n'est jamais un volume d'eau. La mesure des projectiles ne doit pas compter plusieurs fois le même segment.
- La hauteur physique du token, la hauteur des yeux (losHeight), la portée de vision, l'opacité d'un sprite et la lumière sont des données différentes. La moitié du token à la surface signifie état Nager, mais il respire encore et peut regarder dans l'air. Ne pas déplacer le token physiquement pour obtenir un effet de superposition.
- La portée optique est indépendante de la profondeur et de la lumière. Une torche ou la vision dans le noir n'annule pas la turbidité. Le brouillard d'exploration sous-marine ne doit pas révéler durablement la carte.
- L'état Nager est une posture continue, non un choix momentané de mouvement. Nager tant qu'immergé sans pied ; au fond, sortir de l'état Nager, passer de swim à walk et continuer à être soumis à l'apnée si totalement immergé. La marche sur l'eau est une exception à l'entrée automatique depuis la surface, pas une téléportation depuis le fond.

## Historique de l'obscurité : pourquoi les tranches sont revenues

Voir ADR-004 à ADR-007. Les anciennes courbes à seuils arbitraires puis l'overlay PIXI ont été essayés. Le moteur de Foundry traite l'illumination native et la vision via des shaders et caches ; une apparence sombre ne suffit pas à modifier la perception. L'édition locale du DataModel de comportement Region (updateSource) ne mettait pas à jour les meshes effectivement rendus.

Diagnostic de l'instance V13.351/PF1 11.11, rapporté lors du passage v1.5.0 : scène globalement éclairée, token immergé, darknessLevel=0 ; les méthodes canvas.environment.initialize et canvas.effects.illumination.invalidateDarknessLevelContainer existaient. Forcer la darkness globale fonctionnait, mais affectait toute la scène. Modifier uniquement behavior.system.updateSource({mode:0,modifier:.95}) et invalider le cache n'a pas suffi.

Code Foundry examiné pendant ces échanges : AdjustDarknessLevelRegionBehaviorType instancie deux RegionMesh nommés par behavior.uuid, l'un dans canvas.effects.illumination.darknessLevelMeshes, l'autre dans canvas.visibility.vision.light.global.meshes. Les shaders reçoivent mode et modifier lors de l'affichage ou d'un update system du comportement. invalidateDarknessLevelContainer(force=true) marque les textures dirty et trie les meshes selon shader.darknessLevel. Une modification manuelle des deux shaders suivie d'invalidation et perception.update({refreshLighting:true,refreshVision:true}) a visiblement assombri toute la région, pas seulement la profondeur du token.

Autres essais rapportés : brightness du PointVisionSource effectivement modifiée (valeur négative proche de -0,79), mais le shader natif calcule l'ambiance via la texture globale et borne le résultat par le fond. Modifier des uniforms d'illumination n'a pas visiblement changé le résultat. Le masquage PIXI par FOV des meshes natifs n'a pas donné de résultat visible ; un Graphics ajouté à la collection triée peut ne pas avoir de shader. La solution par intersection géométrique n'a pas été poursuivie. Ne pas réactiver ces approches en pensant qu'elles ont été validées.

L'utilisateur a d'abord refusé la superposition de dizaines de régions (couche Regions illisible), puis choisi de revenir aux régions natives avec quatre tranches au maximum. Le 0 % ne crée rien ; les 25/50/75/100 % sont des tranches adjacentes calculées par la loi d'atténuation, arrondies aux cases et tronquées au fond. Ne pas revenir à 40 tranches ni à l'assombrissement global de la scène. Le commentaire historique OVERRIDE est obsolète : le code crée mode 2 (DARKEN). La validation graphique réelle de cette solution n'est pas enregistrée de manière exhaustive.

## Données PF1 v11.11 observées (diagnostics du 24/11)

| Donnée | Chemin vérifié dans un acteur de test |
|---|---|
| Constitution effective | actor.system.abilities.con.total |
| Constitution saisie | actor.system.abilities.con.value |
| Modificateur | actor.system.abilities.con.mod |
| PV | actor.system.attributes.hp.value |
| Charge calculée | actor.system.attributes.encumbrance.level |
| Poids et seuils | actor.system.attributes.encumbrance.carriedWeight / levels |
| Vitesse de nage | actor.system.attributes.speed.swim.total (également base/add/unhindered) |
| Sous-types | actor.system.traits.creatureSubtypes (base/custom/standard/total/names) |
| Nature | actor.system.traits.living, undead, construct ; creatureTypes |

Cas réel anonymisé : Constitution value=9 mais total=8, donc 16 rounds, pas 18 ; encumbrance.level=0, carriedWeight=8.5, seuils 11/23/35, aucune vitesse de nage. Ne pas utiliser la valeur de base pour l'apnée, ni reconstruire les charges à partir du poids absolu. La correspondance encombrement/flottabilité est un arbitrage maison, pas la règle RAW de densité. Un acteur avec vitesse de nage ne respire pas forcément sous l'eau.

Le chat PF1 crée des messages type action avec ActionMessageModel, system.actor, system.item.id, system.action.id, system.rolls et config (p. ex. critMult et cl). Les rolls de niveau ChatMessage peuvent être vides. Un même item/action a produit plusieurs messages, dont une confirmation/variation de critique. Les données fournies ne contiennent pas le type d'activation directement ; il faut résoudre actor.items.get(itemId), puis actions.get(actionId) et activation.type. La structure de résolution reste à vérifier en réel. Les types ciblés standard/full/fullRound ; move/swift/free ne consomment pas de supplément. Éviter la double facturation par carte ; la déduplication actuelle a une limite documentée (ISSUE-007).

Les conditions natives observées comprennent swim, unconscious, dying, dead, stable, etc. Aucune condition de respiration aquatique n'était présente dans la configuration testée. Des modules de conditions supplémentaires existent dans ce monde, mais ils ne doivent pas être exigés.

## Scripts et intégrations

PF1 permet les appels Utilisation (tableau attacks), Après Utilisation et Basculer (variable state). Les scripts doivent être complets, utiliser actor/token dans leur contexte vérifié et écrire des flags booléens ou numériques explicites. Le contrat des flags figure dans [ARCHITECTURE](ARCHITECTURE.md). Exemple de buff simple, Basculer :
```js
if (state) await actor.setFlag("pf1-waters", "waterBreathing", true);
else await actor.unsetFlag("pf1-waters", "waterBreathing");
```
Pour flottabilité neutre, même structure avec buoyancyOverride = "neutral" ; pour rétention du souffle, breathMultiplier = 4. Ces exemples supposent une seule source par flag ; empilement de plusieurs effets non géré (ISSUE-010). Utiliser un vrai booléen true pour waterwalk et respiration, non la chaîne "true". world.underwater est un miroir de compatibilité pour les anciennes automatisations.

## Informations non récupérées

Mémoire locale Codex, anciennes conversations non présentes, configuration réelle des mondes, versions exactes des autres modules, résultats des derniers tests en jeu, règles détaillées de flottabilité extrême vérifiées article par article et éventuelles corrections hors Git. Ne pas inventer ces éléments. En demander un extrait ciblé, anonymisé et nécessaire si un futur diagnostic l'exige ; jamais recopier une sauvegarde de compte ou un monde entier.
