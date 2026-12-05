# Décisions (ADR)

Les dates ci-dessous sont celles de commits ou demandes visibles quand disponibles, UTC pour les commits. Les statuts décrivent les décisions, pas l'état des tests. Les décisions remplacées sont conservées.

## ADR-001 — Module autonome et intégrations explicites
- Date : 2026-11-22 (5a71c93, 1f77a1f) ; statut : acceptée.
- Contexte : isoler le traitement aquatique de Skull & Shackles, préserver les automatisations existantes.
- Décision : module PF1 Waters, Foundry V13/PF1 11.11, ESM sans compilation ; API WATER_API et world.underwater de compatibilité. ZIP via manifeste.
- Alternatives : fonctionnalité enfouie dans module de campagne, dépendance de niveaux ; pas retenues. Justification historique détaillée de l'extraction non disponible.
- Conséquences : module réutilisable ; vérifier les consommateurs de l'API avant de supprimer des exports. [api](../scripts/api.mjs), [manifest](../module.json).

## ADR-002 — Corps d'eau de scène, régions locales et surfaces visuelles
- Date : 2026-11-23 (303fb20, 952717b ; v1.4.19–20) ; statut : acceptée.
- Contexte : plusieurs profondeurs/contours et art pour une seule surface d'eau.
- Décision : registre par scène, bodyId, surface/clarté communes ; géométrie et fond locaux ; Tiles/Drawings non physiques. Supprimer le mode de lecture des anciennes associations Region/Tile à partir de v1.4.20.
- Alternative remplacée : flag waterRegion autonome avec surface et anciens liens région/surface ; migration de secours de la v1.0 décrite dans archive, non actuelle.
- Conséquences : réassocier les anciennes scènes au besoin ; protéger dépendants et conserver IDs. [bodies](../scripts/water-bodies.mjs), [regions](../scripts/water-regions.mjs), [surfaces](../scripts/water-surface-links.mjs).

## ADR-003 — Posture physique et rendu séparés
- Date : 2026-11-22 (6ba2e16, 0a36e78, 39e8a57, c4b7c43, 6124cf6, 068ec7b, e536c67) ; statut : acceptée.
- Problème : immersion et occlusion ne doivent pas déplacer les tokens pour l'art ; des anneaux par défaut et statuts momentanés gênaient l'usage.
- Décision : snap mi-hauteur seulement à la surface en marche, exception waterwalk vraie, Nager continu sans pied ; floating/hasFooting remplacent standing. Répliques émergées, fade et PNG facultatif ratio 1.5 ; ne pas transformer une tuile d'eau en toit.
- Alternatives rejetées/remplacées : anneaux bleus procéduraux (fe722e9), forcer l'élévation lors de tout déplacement, laisser le statut dépendre de movementAction ; ne pas les réintroduire.
- Conséquences : hooks de réconciliation, restoration visuelle et état natif ; tests de chevauchement/occlusion. [state](../scripts/water-state.mjs), [movement](../scripts/water-movement.mjs), [visual-depth](../scripts/water-visual-depth.mjs), [rendering](../scripts/water-rendering.mjs).

## ADR-004 — Perception réelle et brouillard temporaire
- Date : 2026-11-23 (4655600, aced389, 74e67af ; v1.4.14/23/24) ; statut : acceptée.
- Contexte : une simple opacité n'empêche ni vision native ni révélation permanente de la carte.
- Décision : plafonds natifs par token, limite 3D pour les cibles, masquer tout le token (HUD inclus), respecter LOS. Sous l'eau, masquer texture explorée et interdire commit/save de l'exploration temporaire ; rétablir l'exploration antérieure.
- Alternative remplacée : visibilité sans limite intra-région v1.4.8 (61046df) ; rendu seul insuffisant. Avec sources mixtes, suspension conservatrice du fog.
- Conséquences : wrappers sensibles à Foundry V13 et tests en réel requis. [vision](../scripts/water-vision.mjs), [fog](../scripts/water-fog.mjs), [visual-depth](../scripts/water-visual-depth.mjs).

## ADR-005 — Un profil de clarté, portée fixe distincte de lumière
- Date : 2026-11-23 (7f58ea2, 1a7af2f ; v1.4.27–28) ; statut : acceptée.
- Contexte : auparavant distances et profondeur d'atténuation réglées séparément, courbes arbitraires liées à la distance.
- Décision : cinq profils, portée fixe et Beer-Lambert, demi-profondeur ln2/kd ; portée alignée 1.5 m ; ancienne valeur numérique conservée avant choix explicite. La vision dans le noir n'outrepasse pas la turbidité.
- Alternatives remplacées : 36 m/120 ft fixe universel ; 5 % à 5× et 0 % à 20×, plateau 25 % (v1.4.9–10), cap qui varie avec profondeur. Justification : indépendance physique et simplicité de jeu.
- Conséquences : séparation optique/illumination et valeurs de profils dans [water-optics](../scripts/water-optics.mjs). Les anciens défauts de profondeur visuelle Region ne sont pas les portées actuelles.

## ADR-006 — Abandon de l'assombrissement dynamique par point de vue
- Date : 2026-11-23/24 (b405bcf, 888c8ba, 0fd6c1b, 2589fa4, 24afaa8) ; statut : remplacée par ADR-007.
- Contexte : vouloir assombrir selon élévation de l'observateur sans encombrer la couche Regions.
- Essais : comportement local updateSource et cache natif ; calque PIXI ; brightness VisionSource ; suppression des bandes v1.5.0. Les diagnostics ont montré qu'un changement global fonctionne mais affecte toute la scène, que modifier les deux meshes natifs affecte toute la région, et que brightness/shader/mask ne donnaient pas le résultat visible recherché.
- Décision historique : retirer les nombreuses bandes et essayer le natif dynamique. Cette voie a été abandonnée au profit d'une alternative native bornée.
- Conséquences : conserver les enseignements et symboles legacy nécessaires, ne pas réactiver les anciens hooks en parallèle. Voir [MEMORY](MEMORY.md) pour les diagnostics. [native-darkness](../scripts/water-native-darkness.mjs), [global-light](../scripts/water-global-light.mjs), [vision](../scripts/water-vision.mjs).

## ADR-007 — Quatre bandes natives automatiques, seuils par corps
- Date : 2026-11-24 (37870f2, eba9c7c, a70dac7 ; v1.5.1–3) ; statut : acceptée.
- Problème : dizaines de Regions rendent la couche illisible ; dynamique locale non fiable.
- Décision : zéro sans Region, 25/50/75/100 % au maximum par Region physique ; profondeur/clarté suffisantes ; mode DARKEN=2 relatif à scène. Arrondi au seuil d'absorption médian (12.5/37.5/62.5/87.5 %) puis à la case 1.5 m ou 5 ft, seuil positif minimum une case, fond exact. Personnalisation par corps, valeurs croissantes ou égales.
- Alternatives rejetées : retour à 40 tranches, 0 % auxiliaire, modification scène globale ; variante géométrique non poursuivie.
- Conséquences : signatures, nettoyage uniquement des régions générées, exclusivité parent, actualisation automatique. Validation graphique encore à confirmer. [depth-bands](../scripts/water-depth-bands.mjs), [optics](../scripts/water-optics.mjs), [bodies](../scripts/water-bodies.mjs).

## ADR-008 — Gestionnaire racine en liste
- Date : 2026-11-23/24 (a0d44cf, 7d2a12d, 2f51f6f) ; statut : acceptée.
- Contexte : l'utilisateur veut l'expérience de Levels (pas une sélection déroulante).
- Décision : outil racine PF1 Waters, liste de corps, actions directes Modifier/Lumière/Supprimer, création en pied, réouverture après action. DialogV2 V13.
- Alternative remplacée : menu sélection + opération + continuer. Le clic simulé sur Fermer de v1.5.4 a été remplacé par actions natives data-action et close en v1.6.1 suite au bug signalé. Voir ISSUE-001.
- Conséquences : conserver un activeTool non-button valide ; contrôler le vrai comportement UI. [bodies](../scripts/water-bodies.mjs).

## ADR-009 — Natation volontaire via chat en combat
- Date : 2026-11-24 (86e5a95, v1.5.5) ; statut : acceptée.
- Contexte : gérer DD par agitation de l'eau et échec, mais uniquement en combat ; utilisateur veut bouton de jet.
- Décision : DD 10/15/20 ou custom/0 ; au début du tour nageur sans vitesse native ni pied, carte PF1 ; joueur choisit de lancer ; comparaison résultat. Échec léger/grave distincts.
- Alternative rejetée : lancer automatiquement sans intervention et appliquer une descente uniforme à tout échec. La dérive horizontale du courant n'a pas été demandée explicitement.
- Conséquences : clé de tour, droits et contrôle de l'API native. [combat](../scripts/water-combat.mjs).

## ADR-010 — Marche automatique au fond
- Date : 2026-11-24 (a980716, v1.5.6) ; statut : acceptée.
- Contexte : un personnage au fond n'a plus à nager.
- Décision : borner au fond local, swim → walk, retirer Nager et empêcher les cartes de Natation ; maintenir l'immersion et préserver les autres modes spéciaux.
- Alternative : maintenir Nager au fond ; contraire à la demande.
- Conséquences : synchroniser avec dérive, apnée et déplacements. [movement](../scripts/water-movement.mjs), [combat](../scripts/water-combat.mjs).

## ADR-011 — Flottabilité officielle progressive, intégration partielle
- Date : 2026-11-24 (bab34c2, v1.5.7) ; statut : acceptée (objectif réglementaire, implémentation partielle).
- Contexte : utilisateur a choisi le système officiel Aquatic Adventures plutôt que 1.50/3 m fixes. Référence historique : Aquatic Adventures p.42–45, à revérifier lors de travaux RAW.
- Décision : cinq états, direction naturelle et vitesse mémorisée, accélération 3/6/9 m ou 10/20/30 ft, résolution fin du tour, arrêt contrôle et limites physiques.
- Alternatives rejetées : descente fixe ; mouvement forcé au début du tour.
- Conséquences : différences extrêmes, DD 20 particuliers, coût d'action, déséquilibre/AoO non automatisés ; vérifier les règles exactes plutôt que déduire leur sémantique du code. [combat](../scripts/water-combat.mjs), ISSUE-004/005.

## ADR-012 — Approximation de flottabilité selon charge
- Date : 2026-11-24 (e9f3965, v1.5.9) ; statut : acceptée, règle maison.
- Contexte : le poids absolu n'indique pas la capacité de charge ; PF1 calcule déjà l'encombrement.
- Décision : niveaux 0/1 sinking, ≥2 swiftlySinking, aquatique/nage native neutral ; flag acteur buoyancyOverride prioritaire, choix manuel token, sinon auto. Recalcul en cours de jeu. Le sous-type natif a été identifié et corrigé en v1.6.0.
- Alternative : densité réelle et poids corporel, non implémentés ; flottabilité négative identique pour tous remplacée.
- Conséquences : l'utilisateur a accepté cette approximation ; ne pas la présenter comme RAW. [combat](../scripts/water-combat.mjs), [breath](../scripts/water-breath.mjs).

## ADR-013 — Apnée et noyade en combat
- Date : 2026-11-24 (7c3c84b, v1.6.0) ; statut : acceptée.
- Contexte : afficher l'air restant et gérer les règles de noyade sans action manuelle permanente.
- Décision : CON effective ×2, flags d'exemption/bonus, décompte uniquement combat, +1 par action simple/complexe, troisième barre GM+owner, test natif CON DD10 croissant, mort seulement après confirmation MJ. Détection action via IDs item/action, déduplication.
- Alternatives rejetées par choix utilisateur : affichage icône/sous-texte seul, visibilité à tous, mort automatique, simple avertissement sans progression.
- Conséquences : PV et conditions natifs affectés ; déduplication approximative et validation réelle à faire. [breath](../scripts/water-breath.mjs), [combat](../scripts/water-combat.mjs), ISSUE-006/007/009.

## ADR-014 — Noms simples et i18n fr/en
- Date : 2026-11-24 (ea6f409, v1.5.8) ; statut : acceptée.
- Décision : Coule/Coule rapidement/Neutre/Flotte/Flotte rapidement et équivalents anglais, sans préfixe PF1 Waters ; anglais pour toute langue non française.
- Alternative : libellés français partout ou préfixe module ; non souhaités.
- Conséquences : labels localisés, clés persistantes inchangées ; anciennes interfaces non intégralement traduites. [lang](../lang), [combat](../scripts/water-combat.mjs).

## ADR-015 — Autorité, réentrance et conservation
- Date : historique v1.x, dates précises de chaque garde non toutes connues ; statut : acceptée.
- Décision : GM principal pour opérations de combat/écriture automatisée quand possible ; contrôles propriétaire pour jets, guards/maps/signatures pour idempotence, restaurer les valeurs manuelles. Utiliser les flags de propriété pour isoler les modifications.
- Alternative : écriture concurrente de tous clients ; contraire à l'objectif.
- Conséquences : audit multiclient nécessaire car certains helpers testent seulement isGM. [constants](../scripts/constants.mjs), [depth-bands](../scripts/water-depth-bands.mjs), [combat](../scripts/water-combat.mjs), [breath](../scripts/water-breath.mjs).

## ADR-016 — Dépôt autonome et documentation persistante
- Date : 2026-12-06 ; statut : acceptée (demande explicite).
- Contexte : poursuivre depuis un autre compte, ordinateur ou agent sans mémoire privée.
- Décision : AGENTS.md concis, docs spécialisés, audit des sources, archive intégrale README, changelog conservé, .gitignore de sécurité. Aucun changement de code pour une restructuration documentaire.
- Alternatives : mémoire uniquement ChatGPT/Codex ou empiler les notes dans README ; rejetées par objectif de maintenabilité.
- Conséquences : protocole de début/fin obligatoire ; référencer preuves et limites, maintenir STATUS/HANDOVER à chaque session. Pas de version fonctionnelle incrémentée lors de cette opération. [AGENTS](../AGENTS.md), [INDEX](INDEX.md), [AUDIT](AUDIT.md).
