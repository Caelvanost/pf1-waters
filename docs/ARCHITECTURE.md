# Architecture technique

Référence du comportement implémenté : v1.6.1, commit 2f51f6f (24/11/2026). L'attendu figure dans [REQUIREMENTS](REQUIREMENTS.md) ; les divergences dans [KNOWN_ISSUES](KNOWN_ISSUES.md). Les anciens commentaires ne sont pas forcément normatifs.

## Composants et responsabilités

Tout le code d'exécution réside dans scripts/, en ESM. Le manifeste importe uniquement main.mjs et la feuille CSS. Pas de bundler, framework UI externe ni serveur propre.

| Fichier | Responsabilité et symboles importants |
|---|---|
| [constants.mjs](../scripts/constants.mjs) | MODULE_ID, EPSILON, finite, isPrimaryGM, canWriteToken, t |
| [main.mjs](../scripts/main.mjs) | Composition et hooks init/ready, setting partialSurfaceDepth, API |
| [api.mjs](../scripts/api.mjs) | WATER_API et WATER_AUTOMATION gelés, façade publique |
| [water-bodies.mjs](../scripts/water-bodies.mjs) | Registre scène, CRUD, getRegionWaterBody, configureSceneWaterBodies, configureWaterBodyLightDepths, toolbar racine |
| [water-regions.mjs](../scripts/water-regions.mjs) | Validation, association et configuration Regions ; getWaterRegionData, getWaterBottomElevation, pointInsideWaterRegion2D |
| [water-state.mjs](../scripts/water-state.mjs) | Classification physique pure, hauteur, appui, getTokenWaterState |
| [water-movement.mjs](../scripts/water-movement.mjs) | Synchronisation physique/flags/condition PF1 Nager, correction du fond, swim → walk |
| [water-surface-links.mjs](../scripts/water-surface-links.mjs) | Association Tile/Drawing, sync d'élévation, occlusion Tile restaurable |
| [water-rendering.mjs](../scripts/water-rendering.mjs) | Remous PNG facultatifs, sprites et ticker client |
| [water-visual-depth.mjs](../scripts/water-visual-depth.mjs) | Rendu client des tokens, opacité, réplique émergée, LOS et portée 3D, masquage HUD |
| [water-senses.mjs](../scripts/water-senses.mjs) | hasWaterDarkvision : modes de vision/détection, non confondu avec vision nocturne |
| [water-vision.mjs](../scripts/water-vision.mjs) | getTokenUnderwaterVisionLimit, patchWaterTokenRanges/patchWaterTokenVision, rayons natifs et refresh |
| [water-fog.mjs](../scripts/water-fog.mjs) | FogManager/CanvasVisibility, exploration temporaire, restauration display et diagnostics |
| [water-optics.mjs](../scripts/water-optics.mjs) | Profils, Beer-Lambert, unités, inversion et arrondi des seuils |
| [water-depth-bands.mjs](../scripts/water-depth-bands.mjs) | planWaterDepthBands, syncSceneWaterDepthBands, signature et cycle de vie des régions auxiliaires |
| [water-native-darkness.mjs](../scripts/water-native-darkness.mjs) | Comportement natif historique, ensureNativeWaterDarknessBehavior, exclusivité parent/tranches ; helpers dynamiques anciens |
| [water-global-light.mjs](../scripts/water-global-light.mjs) | hasSceneGlobalIllumination et facteurs optiques ; overlay dynamique historique non branché par main |
| [water-projectiles.mjs](../scripts/water-projectiles.mjs) | measureProjectileWaterDistance : fraction immergée d'un segment 3D échantillonné |
| [water-combat.mjs](../scripts/water-combat.mjs) | Cards, DD, rollSkill, choix flottabilité, snapshots et dérive ; coordination apnée |
| [water-breath.mjs](../scripts/water-breath.mjs) | Respiration, capacité, barre, consommation, tests Constitution, stades de noyade |

[styles/pf1-waters.css](../styles/pf1-waters.css) contient les styles des dialogues et du gestionnaire. [lang/fr.json](../lang/fr.json) et [lang/en.json](../lang/en.json) : ressources i18n partielles ; combat et apnée ont également des tables embarquées.

```mermaid
flowchart TD
  Main["main.mjs / init + ready"] --> Registry["water-bodies / Scene"]
  Registry --> Regions["water-regions / volumes"]
  Registry --> Surface["water-surface-links / art"]
  Registry --> Optics["water-optics"]
  Regions --> State["water-state / géométrie"]
  State --> Movement["water-movement"]
  State --> Visual["water-visual-depth + rendering"]
  State --> Vision["water-vision"]
  Vision --> Fog["water-fog"]
  Optics --> Vision
  Optics --> Bands["water-depth-bands"]
  Regions --> Bands
  Bands --> Native["water-native-darkness / exclusivité"]
  Regions --> Projectiles["water-projectiles"]
  State --> Combat["water-combat"]
  Combat --> Breath["water-breath"]
  Combat --> Movement
  Main --> API["api.mjs"]
```

Le graphe est conceptuel (pas un graphe exact d'import). Des imports circulaires existent entre regions/bodies/vision/native-darkness/global-light ; éviter les effets de bord à l'évaluation de module. Le code est chargé avant que certains globals Foundry soient prêts.

## Cycle de vie

- init : setting world partialSurfaceDepth=true, exposition de game.modules.get("pf1-waters").api, hooks mouvement/rendu/bandes/visuels/surfaces/régions, updateScene sur waterBodies et getSceneControlButtons. Le système est vérifié lors de ready.
- ready (PF1) : hooks fog, vision, breath, combat ; synchronisation du mouvement/immersion et des surfaces, rafraîchissement visuel/vision ; GM synchronise les tranches sur les scènes du monde et assure le comportement natif sur la scène active ; remous.
- updateToken (position, élévation, dimensions, movementAction, waterwalk) : calcul de posture et flags, réconciliation des visuels et du compteur ; canWriteToken choisit GM actif ou propriétaire en l'absence de GM. Les hooks ActiveEffect réappliquent la condition Nager si nécessaire.
- updateScene sur registre : surface commune et seuils propagés. Événements Region : calcul géométrique/rendu ; ignorer les auxiliaires waterDepthLightBand. Bandes : scheduler différé 80 ms et map de synchronisation par scène.
- canvasReady : réconciliation des états. Les couches PIXI et patchs temporaires doivent être nettoyés à la destruction du token/canvasTearDown selon leur sous-système.
- combatStart/updateCombat : snapshot du combattant courant, clé combatId:round:combatantId ; file locale par combat sur GM principal. À l'avance de tour, fin d'apnée du précédent puis dérive, puis début d'apnée et carte de Natation du nouveau. Pas de dérive sur un retour arrière volontaire. Ce flux a des cas limites de reprise/avances rapides (ISSUE-008).
- createChatMessage / renderChatMessageHTML : identifier les cartes et résultats par flags ; rendre les contrôles selon permissions, réévaluer contexte. Les messages PF1 action sont utilisés pour l'apnée.

## Persistance et contrat de données

Scope de référence : pf1-waters. Pas de base de données propre. Les flags appartiennent aux documents Foundry ; ne jamais remplacer l'objet flags entier. Les données dérivées doivent être recalculables.

| Document / scope | Clé et forme | Sémantique |
|---|---|---|
| Scene | waterBodies : [{id,name,surface,waterClarity,visionEnabled,visionRange,visionHalfDepth,swimDC?,lightDepths?}] | Registre canonique. ID stable ; seuils facultatifs en unités scène. Pas de fond commun. Profil choisi prime sur anciennes valeurs numériques ; anciennes valeurs préservées jusqu'au choix explicite. |
| Region physique | waterRegion : {enabled,bodyId,depth,ringPng?,ringScale?,visibilityDepth?} | Référence obligatoire à un corps existant. Fond = surface - depth ; null = non borné. PNG facultatif, ratio par défaut 1.5. |
| Region auxiliaire | waterDepthLightBand : {sourceId,index,signature} | Géométrie copiée, bornes natives, locked, visibility:0 ; pas de waterRegion. Signature inclut plan/formes/source et version de schéma historique 1.5.3. |
| RegionBehavior parent | nativeWaterDepth, depthBandsManaged, depthBandsPreviouslyDisabled (booléens) | Comportement géré identifié, neutralisé pour ne pas se cumuler ; restaurer état précédent si désassociation. Ne pas toucher les comportements manuels. |
| Tile / Drawing | waterSurface : {enabled,bodyId,syncElevation,visibilityDepth,keepVisible,previousOcclusionMode} | Visuel seulement. Tile occlusion.mode=NONE si keepVisible ; sauvegarde/restauration du mode précédent. |
| Token | physicalHeight? | Hauteur explicite >0 en unités scène ; sinon max(width,height) × grid.distance. |
| Token | waterMovement : {inWater,hasFooting,floating,regionId,surface,depth,bottomElevation,swimElevation} | Cache de posture, remplacé par états faux à la sortie ; ne pas considérer comme source géométrique. |
| Token | underwater, floating, hasFooting | Miroirs booléens ; world.underwater est aussi écrit pour compatibilité. |
| Token | waterwalk (scope pf1-waters ou world) | Seulement true booléen ; évite le snap depuis la surface en marche. |
| Token | buoyancy | auto ou swiftlySinking/sinking/neutral/rising/swiftlyRising. Absence = auto. |
| Actor | buoyancyOverride | Force un des cinq états, priorité sur token et calcul. |
| Actor | waterBreathing, noBreathing, breathMultiplier, breathBonus | Exemptions booléennes ; multiplicateur 2 et bonus 0 par défaut. |
| Token | breath : {spent,checks,stage,pending,lastFinished,actionKeys,failedTurn?,deathId?} | Compteur consommé, pas valeur max figée. stage 0 apnée, 1 inconscient, 2 mourant, 3 confirmation, 4 mort confirmée. Reset si respiration possible ; pending et clés anti-doublon. |
| Combatant | combatBuoyancy : {key,round?,speed} | Vitesse signée en pas de 10 ft/3 m, limitée à ±3 ; mémoire du round précédent. |
| ChatMessage | swimTurnCard, swimTurnResult, breathCheck, breathResult, breathDeath | Identité, résultat, DD et/ou contexte de carte ; données de contrôle, pas source physique. |

Les valeurs persistantes techniques restent en anglais quelle que soit la langue du client. Ne pas déduire d'identifiants à partir d'un libellé traduit. En présence d'acteurs liés partageant plusieurs tokens, le compteur est token-local mais les PV/conditions sont actor-local (ISSUE-009).

## Géométrie et perception

getTokenWaterState choisit une région 2D dont le volume recouvre la hauteur du token, sinon un candidat de secours ; bottom=élévation, top=élévation+hauteur. L'état fullySubmerged est vrai si le sommet est à la surface ou en dessous (epsilon). intersectsSurface est distinct. getWaterObserverEyeElevation préfère losHeight ; fallback sommet physique. pointInsideWaterRegion2D sonde une élévation dans les limites natives pour éviter le rejet d'un volume profond par un test à z=0. L'appui au fond dépend du fond local ; un déplacement dépassant le fond est borné hors vol. La surface d'un corps d'eau peut être partagée, mais ne pas unir arbitrairement des volumes de scènes distinctes.

Vision : water-vision enveloppe les getters réels de la classe Token résolue (sightRange, lightPerceptionRange, optimalSightRange), les données du VisionSource ; conversions unités/pixels selon grid. Rayon minimal d'un pixel quand zéro serait interprété comme illimité. Ne pas persister sight/light dans les documents. Le test visuel 3D de water-visual-depth complète le rayon 2D natif et ne doit pas outrepasser LOS/murs, hidden ou brouillard. Les répliques et l'opacité ne changent pas elevation.

Fog : la texture explorée est masquée localement si un observateur actif est sous l'eau ; commit/save et formes en attente sont gardés/discardés pour empêcher l'exploration persistante. Avec plusieurs observateurs, suspension conservatrice de tous les commits de fog du client ; préserver l'exploration antérieure et ne jamais écrire ni effacer directement FogExploration.

Projectiles : segment entre centres XY et élévations de base des deux tokens d'une même scène ; 16 à 2048 échantillons, 8 par case demandés par défaut, pas de cumul entre régions qui se recouvrent. Distance horizontale native measurePath si disponible, Euclide en secours ; résultat distance/fraction/totalDistance/unit/samples/touchedRegionIds. Ne calcule ni attaque, ni trajectoire balistique, ni collision mur.

## Optique et illumination actuelle

| Profil | kd (m^-1) | Portée (m) |
|---|---:|---:|
| crystal | .035 | 40.5 |
| clear (défaut) | .07 | 25.5 |
| slightlyMurky | .15 | 12 |
| murky | .30 | 6 |
| silty | .70 | 1.5 |

Transmission T(d)=exp(-kd*d), demi-profondeur ln(2)/kd. En unités scène, T(d)=2^(-d/halfDepth). Portée horizontale est une approximation de jeu distincte de kd. Les seuils automatiques de début de tranche sont -halfDepth*log2(1-(niveau-.125)) pour niveaux .25/.50/.75/1 ; arrondis au multiple de 1.50 m (5 ft), minimum une case si profondeur brute positive. Zéro demi-profondeur : seule tranche 100 % à partir de la surface. Les tranches coïncidentes/vides sont omises et le fond réel est conservé. Sans global illumination, pas de tranche. Les valeurs personnalisées sont positives ou nulles, croissantes au sens large, stockées sous lightDepths. RegionBehavior type adjustDarknessLevel, mode=2, modifier=niveau ; le 0 % n'a pas d'auxiliaire. La signature évite les écritures quand le plan ne change pas. Ne supprimer que les régions générées dont le sourceId correspond.

Les routines historiques refreshWaterGlobalLighting/registerWaterGlobalLightingHooks et refreshNativeWaterDarkness/registerNativeWaterDarknessHooks existent mais ne sont plus enregistrées dans main. Des helpers de brightness sont encore exposés pour compatibilité, alors que le chemin normal conserve la luminosité native du VisionSource. Attention aux doublons si un autre module appelle explicitement ces anciennes fonctions.

## Combat et apnée (implémentation, non garantie RAW exhaustive)

getSwimTurnContext vérifie combat démarré, combattant non defeated, token/actor, aucune vitesse de nage, immersion sans pied, DD >0 (défaut 10). Carte au début du tour, rollSkill("swm",{skipDialog:false}), comparaison au DD, clés de résultat. Le GM principal résout la dérive au tour suivant. nextBuoyancySpeed : succès = 0 ; échec léger à vitesse nulle = 0 ; échec grave ou pas de test accélère selon signe ; plafond ±3 ; neutre ralentit. Les états swiftlySinking/sinking (et rising extrême/ordinaire) partagent le signe et la même accélération. buoyancyDestination borne au fond et à la posture de surface (mi-hauteur). Une immersion grave peut mettre le sommet sous la surface. Arriver au fond déclenche le mécanisme de marche. Voir [ISSUE-004/005/008](KNOWN_ISSUES.md).

breathStatus ne dépend ni de la vitesse de nage ni du pied : pleinement immergé et incapable de respirer. breathCapacity = floor(max(0, Constitution effective × multiplicateur + bonus)). canBreatheUnderwater utilise flags actor, undead, construct et sous-type aquatic/aquatique. beginBreathTurn émet une carte à réserve épuisée, inconscience immédiate = réserve épuisée. finishBreathTurn consomme 1 ou fait progresser la noyade. actionActivation résout les références action/item du message PF1 ; standard/full/fullRound comptent +1, dédupliqués par action/item/tour. Les actions inconnues sont ignorées (pas de coût automatique). rollAbilityTest("con",{skipDialog:false}) et extraction du total tentés côté propriétaire ; le GM applique le résultat. Étapes PV plafonnés à 0 puis -1 et conditions ; mort uniquement après DialogV2.confirm. Des limites de validation, de chronologie et de visibilité sont consignées dans [KNOWN_ISSUES](KNOWN_ISSUES.md).

Barre : Container PIXI attaché au placeable, Graphics + Text, WeakMap, non interactive ; taille relative au token, position sous le token, affichage pour GM/owner et token visible. Coloration bleu/orange ≤25 %/rouge à zéro. Elle ne modifie pas les barres Foundry. À vérifier : PIXI réellement fourni, position, recouvrement, visibilité et réinitialisation.

## API et points d'extension

Façade : game.modules.get("pf1-waters")?.api (voir [api.mjs](../scripts/api.mjs)). Exemples de lecture en console :
```js
const api = game.modules.get("pf1-waters")?.api;
const token = canvas.tokens.controlled[0];
console.log(api?.getTokenWaterState(token));
console.log(api?.waterVisionDiagnostics());
console.log(api?.waterDepthBandDiagnostics());
```

Contrat public : WATER_CLASSIFICATION, waterAutomation (getState/isUnderwater/getBottomElevation/hasFooting/syncMovement/syncToken/syncScene/measureProjectileWaterDistance et autres), API de registre et association, états, surface, visuels, vision/fog et diagnostics. Les exports de water-breath et water-combat ne sont pas tous exposés dans la façade ; ne pas inventer une méthode API breathStatus/getBuoyancy publique. Ajouter une API seulement avec contrat et tests. Pour scripts PF1, utiliser les flags documentés, pas des structures privées de chat.

Dépendances runtime : Foundry V13, système PF1 v11.11 cible, globals Hooks, game, canvas, ui, CONFIG, CONST, foundry.applications.api.DialogV2, PIXI, ChatMessage et fonctions moteur. Certaines API sont privées ou spécifiques v13 ; vérifier sur le build réel. Aucun SDK Levels requis.
