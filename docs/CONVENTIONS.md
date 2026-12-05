# Conventions

Voir [AGENTS](../AGENTS.md) pour le protocole et les autorisations. Ces conventions pérennisent les pratiques observées et ajoutent des règles pour les nouvelles contributions ; elles ne justifient pas un reformatage général.

## Code et données

- ESM natif (.mjs), imports relatifs avec extension, exports nommés. Fichiers water-*.mjs par responsabilité. Fonctions camelCase, constantes et enums UPPER_SNAKE_CASE ; pas de renommage massif sans motif.
- Préférer helpers purs pour géométrie, calculs et décisions ; isoler hooks, UI, accès documents et PIXI. Normaliser token.document ?? token si le contrat accepte les deux.
- Pour chaque nouveau flag, préciser scope, document, type, défaut, autorité d'écriture et migration dans ARCHITECTURE. Ne jamais écraser tous les flags. Distinguer 0, null, undefined et chaîne vide ; vérifier Number.isFinite. Fond null = illimité ; booléens stricts.
- Enregistrer les hooks une seule fois ; filtrer changements, scène et autorité, éviter les boucles. Libérer resources PIXI, tickers, caches et patchs lors des changements de scène. Guards de réentrance et clés persistantes de tour si pertinent.
- Respecter valeurs natives, permissions, fog, LOS, hidden, autres modules. Ne pas modifier le modèle PF1 quand une API native convient. Vérifier les retours des méthodes réelles ; mocks fidèles et test d'intégration.
- Commentaires : expliquer pourquoi, contraintes V13, unités, règles maison et API fragiles. Corriger les commentaires périmés. Échapper noms et chaînes HTML ; valider données avant sauvegarde.
- DialogV2 standard actuel, pas de retour à DialogV1 ou manipulation DOM fragile sans justification.
- Journalisation : préfixe MODULE_ID pour diagnostics, console.warn/error avec contexte minimal ; avertissement UI exploitable si opération échoue. Pas de logs sensibles, spam par frame, ou erreurs silencieusement avalées sans stratégie.

## i18n et UX

Français/anglais pour toute nouvelle chaîne, anglais si autre langue ; conserver clés techniques stables. Utiliser lang/fr.json et lang/en.json et localisation Foundry lorsque possible ; les tables embarquées combat/apnée sont une dette à unifier, pas une invitation à dupliquer davantage. Les anciennes interfaces sont partiellement françaises (ISSUE-012). Noms de statuts sans préfixe module. Une carte de chat doit rester compréhensible, action volontaire, contrôle désactivé si périmé, erreurs visibles. Préserver visibilité GM/propriétaire.

## Git, versions et documentation

- Branche de référence main. Une modification = objectif clair, diff minimal, pas de fichiers générés ni secrets. Branche temporaire si nécessaire ; supprimer seulement branches réellement obsolètes et intégrées, avec autorisation. Pas de force-push/rebase publié. Ne pas écraser travaux locaux.
- Commits descriptifs ; historique mêle Conventional Commits (feat/fix/test/chore) et PF1 Waters vX.Y.Z. Pour nouveaux commits préférer feat(scope), fix(scope), docs, test, chore ; version dans commit release si applicable.
- SemVer comme convention pour nouvelles versions : patch correctif, minor ajout compatible, major rupture justifiée ; ne pas réinterpréter numéros historiques. Version livrée cohérente manifeste/ZIP/tag. Ne pas annoncer release tant que l'asset n'est pas vérifié.
- Documentation seule : entrée Non publié si significative ; ne pas modifier version pour forcer workflow. Mettre à jour STATUS/HANDOVER à chaque session et autres documents selon AGENTS. Liens relatifs, IDs ADR/REQ/ISSUE, dates et sources.
- Scripts fournis au propriétaire : version complète prête à copier-coller, préciser section Utilisation / Après Utilisation / Basculer et variables attendues. Voir [MEMORY](MEMORY.md).

## Sécurité

Pas de jeton GitHub, auth/identifiants, fichiers de compte, dumps de monde, journaux de campagne, sauvegardes locales ou PDF propriétaires. .gitignore n'empêche pas la publication de fichiers déjà suivis : vérifier le diff. Dépôt public à l'audit. Ne pas réécrire l'historique sans procédure de sécurité explicitement autorisée.
