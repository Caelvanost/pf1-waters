# Tests et validation

## Stratégie et preuve disponible

Niveau 1 : fonctions pures et mocks Node (node:test, assert/strict). Niveau 2 : cycle document/hook avec mocks. Niveau 3 : environnement Foundry V13 + PF1 v11.11 réel, deux clients minimum si permissions/vision. Niveau 4 : installation depuis ZIP. La CI actuelle couvre surtout niveaux 1 et 2, syntaxe, JSON et emballage ; elle ne lance pas Foundry.

État vérifié le 06/12/2026 :
- commit fonctionnel 2f51f6f99fe1c3c64f519af2d0acc06f541fe23e, workflow [45434693745](https://github.com/Caelvanost/pf1-waters/actions/runs/45434693745) completed/success, release [v1.6.1](https://github.com/Caelvanost/pf1-waters/releases/tag/v1.6.1) et asset pf1-waters-v1.6.1.zip présents.
- v1.6.0 : [45434188816](https://github.com/Caelvanost/pf1-waters/actions/runs/45434188816) success. Runs récents v1.5.2–1.6.1 interrogés : success. Ne pas extrapoler aux autres commits sans preuve.
- Pas de réexécution des tests dans le runtime de restructuration documentaire : absence de clone local et DNS bloqué. Code et tests inchangés. Ne pas écrire « testé dans Foundry » à partir de ces résultats.
- Pas de couverture instrumentée. 15 fichiers, 196 déclarations statiques commençant par test( à la racine d'une ligne, pas un nombre attesté de cas exécutés par le runner (boucles/sous-tests éventuels).

## Inventaire de la suite

| Fichier | Couverture observée | Déclarations statiques |
|---|---|---:|
| [water-bodies](../tests/water-bodies.test.mjs) | CRUD, fonds/surface, association, conservation seuils | 8 |
| [water-breath](../tests/water-breath.test.mjs) | CON, bonus, sous-types/exemptions, activation | 4 |
| [water-combat](../tests/water-combat.test.mjs) | speed, résultat, clé, accélération, limites, labels, charge/override | 10 |
| [water-depth-bands](../tests/water-depth-bands.test.mjs) | plans, tranches vides, fond, idempotence, GM, arrondi, custom | 8 |
| [water-fog](../tests/water-fog.test.mjs) | sources, commit/save, affichage, restauration | 8 |
| [water-global-light](../tests/water-global-light.test.mjs) | optique et overlay historique, perception | 28 |
| [water-native-darkness](../tests/water-native-darkness.test.mjs) | calcul, exclusivité parent, droits | 3 |
| [water-optics](../tests/water-optics.test.mjs) | profils, loi, inversion, legacy | 6 |
| [water-region-dialog](../tests/water-region-dialog.test.mjs) | taille, scroll, FilePicker non modal | 1 |
| [water-rendering](../tests/water-rendering.test.mjs) | PNG, ratio, mouvement, destruction | 9 |
| [water-root-controls](../tests/water-root-controls.test.mjs) | toolbar, liste, actions Modifier/Lumière avec mock | 7 |
| [water-state](../tests/water-state.test.mjs) | physique, flags, waterwalk, vol, Nager, fond, géométrie | 38 |
| [water-surface-links](../tests/water-surface-links.test.mjs) | liaison, élévation, occlusion/hidden et restauration | 10 |
| [water-vision](../tests/water-vision.test.mjs) | rayon natif, profils, getters, luminosité conservée | 18 |
| [water-visual-depth](../tests/water-visual-depth.test.mjs) | sprites/opacité/LOS, HUD, portée 3D | 38 |

## Commandes

```sh
for script in scripts/*.mjs; do node --check "$script" || exit 1; done
node --test tests/*.test.mjs
node --test tests/water-combat.test.mjs tests/water-breath.test.mjs
node -e 'for(const p of ["module.json","lang/fr.json","lang/en.json"]) JSON.parse(require("node:fs").readFileSync(p,"utf8"))'
git diff --check
```
Mocks avec globals game/canvas/foundry ; éviter contexte global partagé sans isolation. Pour une nouvelle fonctionnalité, ajouter succès, échec, idempotence et données absentes. Pour bug, reproduire avant correctif si possible.

## Matrice manuelle minimale (non exécutée par cet audit)

| ID | Montage / actions | Attendu |
|---|---|---|
| MAN-01 | Monde PF1 v11.11, install ZIP, relancer client. MJ ouvre Corps d'eau ; créer A/B, modifier B par texte et icône, configurer lumière, annuler, supprimer vide, tenter supprimer lié. | Bonne fenêtre, bon ID, retour liste, fermeture, aucun dépendant perdu. Contrôle joueur non GM. ISSUE-001. |
| MAN-02 | Surface 0, fonds -3/-9 et illimité, régions voisines même corps ; token 1×1 et 2×2. Marcher à 0, sauter depuis +3, monter en nage, waterwalk true puis false, voler et atteindre fond. | Snap seulement entrée à surface ; état, flags, marche et géométrie corrects ; pas de téléportation. |
| MAN-03 | Lier Tile/Drawing, changer surface, délier ; tuile transparente/hidden, occlusion original, changement manuel après lien. PNG optionnel, mouvement animé, ratio. | Visuels uniquement, synchronisation/restauration correctes, absence de ghost et de PNG sans choix. |
| MAN-04 | Scène global light, corps clair puis trouble, profondeur 1/30/100 m, scènes ft ; custom coïncidents. Modifier formes, supprimer source, répéter sync. Deux GM. | ≤4 auxiliaires par Region, alignement, profondeur exacte, pas de zéro/vides, aucune région manuelle supprimée, pas de doublon. Contrôler comportement natif par niveau. |
| MAN-05 | Deux clients à profondeurs différentes, vision normale/nocturne/darkvision, torche et murs, cible à limite 3D et au-delà, vue surface. Émersion et changement de scène. | Turbidité respecte rayons/LOS, lumière native, token/HUD pas révélés hors portée, pas d'overlay global, aucun fog permanent sous l'eau, exploration antérieure restaurée. |
| MAN-06 | Combat DD0/10/15/20/custom, nageur sans vitesse, nageur natif, pied, token hors eau ; cliquer carte owner, annuler, cliquer non-owner, changer tour. | Une carte éligible par round, jet PF1, résultat exact, aucune carte hors combat, boutons obsolètes inactifs. |
| MAN-07 | Corps profond, 4 tours sans contrôle ; succès après descente, échec léger/grave, neutral/rising, arrivée fond/surface, retrait équipement, override, recharge client. | Pas de double dérive ; 3/6/9/9 m, arrêt si contrôle/limites ; charge actualisée ; mode walk au fond. Documenter cas RAW incomplets. |
| MAN-08 | CON total 8, token partiellement puis entièrement immergé ; fin tour, action standard, full, move, swift/free, attaque à plusieurs messages, deux usages même ID, marche au fond, respiration magique. | 16 au départ, -1 par tour, +1 par action admissible, déduplication, aucune consommation hors combat, reset à respiration. Mesurer limites ISSUE-007/017. |
| MAN-09 | PJ de test à réserve faible, propriétaire et joueur tiers, MJ ; changer taille/zoom, occlusion, profondeur, langue, changement de scène, ressources natives. | Barre indépendante, GM/owner seulement, texte/couleurs, absence de fuite et pas de superposition indésirable. |
| MAN-10 | Monde de copie : réserve zéro, CON succès DD10 puis 11, annulation et réponse tardive, échec, 0 PV/inconscient, -1/mourant, confirmation refusée puis acceptée. Remonter avant confirmation, combat terminé, acteur lié. | DD progressif, stades une seule fois, pas de mort sans confirmation, pas d'écrasement de PV plus bas, sauvetage interrompt progression ; conditions d'autres causes préservées. ISSUE-009 prioritaire. |
| MAN-11 | Changer round/turn rapidement, reculer, recharger GM, autre GM actif, combattant retiré/defeated, deux combats, carte effacée. | Pas de duplication, état cohérent, échecs visibles, pas de progression hors combat. |
| MAN-12 | Français puis anglais puis langue tierce ; vérifier statuts, dialogues, cartes, erreurs. | Noms sans préfixe et fallback anglais ; repérer anciennes chaînes françaises (ISSUE-012). |

## Lacunes prioritaires

Apnée : 4 tests purs, pas de couverture de bout en bout des hooks, autorisations, réserve persistante et décès. Natation : surtout calculs, pas appel PF1 réel. Éclairage historique : nombreux mocks sans garantir rendu V13. Ajouter tests d'intégration simulés puis validation réelle. Tester prioritairement les opérations modifiant PV et Regions, sur copie du monde.

Avant publication : tests pertinents verts, diff et manifest cohérents, résultats manuels disponibles pour changements API/UX ou signalés non faits ; CI exacte et ZIP vérifiés, rapport risques résiduels. Ne pas déclarer fonctionnalité entièrement opérationnelle si seuls helpers testés.
