# Passation — nouvel agent sans mémoire préalable

Date : 2026-12-06. Dépôt Caelvanost/pf1-waters, main. Version installable 1.6.1 ; code de référence 2f51f6f. Ce document est une synthèse de reprise, pas un deuxième registre de spécifications.

## Lire dans cet ordre

1. [AGENTS](../AGENTS.md) : protocole et règles impératives.
2. [STATUS](STATUS.md) : versions, preuves, travaux.
3. [INDEX](INDEX.md) : où trouver le reste.
4. [REQUIREMENTS](REQUIREMENTS.md) et [DECISIONS](DECISIONS.md) : objectifs et arbitrages du propriétaire.
5. [MEMORY](MEMORY.md) : connaissances des échanges, essais d'éclairage échoués et données PF1 réelles.
6. [ARCHITECTURE](ARCHITECTURE.md) : fichiers, fonctions, flags, hooks.
7. [KNOWN_ISSUES](KNOWN_ISSUES.md), [TESTING](TESTING.md), [ROADMAP](ROADMAP.md), [DEVELOPMENT](DEVELOPMENT.md) selon tâche.

L'ancien README est archivé [ici](HISTORICAL_README.md), non normatif. Ne pas en extraire une promesse actuelle sans vérifier code.

## Résumé essentiel

- Pathfinder 1e, Foundry V13, PF1 11.11, module autonome ; code ESM et tests Node, pas de build.
- Corps d'eau logique par scène ; Regions = volumes/fonds, Tile/Drawing = art, éclairage = régions auxiliaires indépendantes. Ne pas mélanger.
- Clarté fixe portée optique et demi-profondeur ; éclairage natif quatre tranches maximum, 0 % sans région, arrondi aux cases. Les approches dynamiques locales, overlay et brightness ont été essayées et remplacées ; ne pas les réintroduire par réflexe.
- Posture Nager continue sans pied ; au fond swim→walk, pas de carte Natation, mais apnée si immergé. DD selon agitation du corps, cartes seulement en combat, jet volontaire natif PF1. Flottabilité progressive en fin de tour, approximation d'encombrement approuvée.
- Apnée : CON totale effective ×2, flags d'exemption/bonus, barre supplémentaire GM+owner, coût actions standard/full, décompte combat seulement, DD Constitution croissant et mort avec confirmation MJ.
- Préférences : interfaces françaises + anglais de repli, noms états sans préfixe, scripts d'objets complets, release installable pour version fonctionnelle autorisée.

## Reprise immédiate

Dernière demande fonctionnelle avant restructuration : corriger Modifier du gestionnaire. Correctif 1.6.1 publié, CI verte ; reste à vérifier vrai cycle DialogV2. Commencer par MAN-01 sur v1.6.1. Si propriétaire confirme bug résolu, noter date/build et clôturer ISSUE-001. Sinon capturer erreur console et vérifier handler natif actions/this.close, sans revenir au clic simulé sur Fermer. Éviter de toucher natation/apnée pour problème UI.

Ensuite, tester sur copie de monde jets et noyade (R-02/03). Barre et cycle apnée ont peu de tests, la mort touche des données d'acteur : ne pas tester avec PJ de campagne. Vérifier déduplication actions et ordre tours ; compléter flottabilité RAW après lecture fiable des règles. Ne pas traiter une proposition de dérive horizontale comme demande acquise.

## Commandes rapides et preuve

```sh
git status --short --branch
git log -5 --oneline
git diff
git diff --cached
node --test tests/*.test.mjs
```
Voir [DEVELOPMENT](DEVELOPMENT.md) pour syntaxe, JSON, packaging et déploiement. CI v1.6.1 (45434693745) confirmée, mais aucun test en monde réel de dernière release attesté. Via connecteur distant, comparer SHA et blobs ; signaler worktree local inaccessible.

## Informations manquantes et précautions

Mémoire locale Codex, anciens chats non fournis, état monde/installation utilisateur, modifications locales, diagnostics de retour de jet natif et validation graphique. Ne pas inventer. Captures/exports bruts non copiés en Git ; demander extraits ciblés anonymisés si besoin. Source officielle Aquatic Adventures à revérifier pour achever exceptions de flottabilité. Configuration exacte des modules complémentaires varie.

À chaque fin de session, mettre à jour STATUS et ce document, puis les autres documents pertinents selon AGENTS. Indiquer clairement fait, testé, publié ou reste à faire. Ne pas s'appuyer sur un assistant spécifique ou sa mémoire pour reprendre.
