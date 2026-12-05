# AGENTS — PF1 Waters

Module Foundry VTT v13 pour Pathfinder 1 (système PF1 v11.11 cible), issu du projet Skull & Shackles. Dépôt `Caelvanost/pf1-waters`. La mémoire de référence est dans ce dépôt, pas dans un compte ChatGPT/Codex. Documentation en français ; identifiants techniques en anglais.

## Début de session (obligatoire)

1. Lire ce fichier, [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md), puis [INDEX](docs/INDEX.md).
2. Lire les sections pertinentes de [REQUIREMENTS](docs/REQUIREMENTS.md), [ARCHITECTURE](docs/ARCHITECTURE.md), [DECISIONS](docs/DECISIONS.md), [KNOWN_ISSUES](docs/KNOWN_ISSUES.md) et [MEMORY](docs/MEMORY.md).
3. Vérifier branche, HEAD, `git status --short --branch`, `git diff`, `git diff --cached`, fichiers non suivis et état distant. Ne jamais supposer un arbre propre. Si seul un connecteur Git distant est disponible, signaler l'impossibilité d'inspecter l'arbre local.
4. Identifier contraintes, décisions, risques de régression et périmètre avant d'éditer.

## Règles permanentes

- Pathfinder 1re édition exclusivement. Vérifier les règles pertinentes dans les livres disponibles ou une référence fiable (p. ex. pathfinder-fr.org, Aquatic Adventures) ; distinguer règles, approximations et arbitrages maison. Ne jamais supposer une API PF1/Foundry : vérifier la version réelle.
- Ne pas casser les flags, interfaces publiques ni comportements validés. Séparer volume physique, surface visuelle, vision, éclairage, natation, apnée. Respecter murs, vision native et brouillard de guerre. Pas de dépendance obligatoire à Levels.
- Conserver les préférences utilisateur : 4 régions auxiliaires au plus par région physique (25/50/75/100 %, zéro sans région), seuils 1,50 m/5 ft ; tests de Natation et décompte d'air uniquement en combat ; barre d'air réservée aux propriétaires/MJ ; confirmation MJ avant mort. Voir les spécifications pour les détails.
- Les nouveaux libellés utilisateur doivent être français et anglais (anglais de repli), sans préfixe du module pour les états de flottabilité. Utiliser les identifiants persistants, non les labels, dans la logique.
- Pour toute macro ou script d'objet fourni à l'utilisateur, rendre le script complet prêt à copier-coller. Les appels PF1 disponibles sont Utilisation (dont tableau `attacks`), Après Utilisation, Basculer (dont `state`). Ne pas présumer d'autres variables sans vérifier.
- Préserver les modifications existantes ; changements minimaux et liés à la tâche. Ne pas répéter une approche rejetée sans justification (ADR). Journaliser les échecs significatifs et éviter les doubles écritures.
- Aucun secret, identifiant privé, sauvegarde de monde, auth ChatGPT/Codex ou copie brute de logs sensibles dans Git. Ne pas copier aveuglément .codex. Pas de force-push, réécriture d'historique, suppression de branche utile ou changement destructif sans autorisation.
- Pas de commit ni push sans autorisation explicite, sauf consigne permanente contraire applicable. L'utilisateur a demandé les releases installables pour les mises à jour du module : si une version fonctionnelle est autorisée, mettre à jour module.json et le workflow, publier le ZIP de release, vérifier CI/release, supprimer seulement les branches de développement devenues inutiles et sûres à supprimer. Une restructuration documentaire seule ne change pas la version du module. Ne pas déclencher une republication inutile.

## Vérification et déploiement

Pas de compilation ni de dépendance npm actuellement. Sur une copie locale du dépôt :
```sh
for script in scripts/*.mjs; do node --check "$script" || exit 1; done
node --test tests/*.test.mjs
node -e 'for(const p of ["module.json","lang/fr.json","lang/en.json"]) JSON.parse(require("node:fs").readFileSync(p,"utf8"))'
git diff --check
```
Le workflow [.github/workflows/publish-release.yml](.github/workflows/publish-release.yml) valide et publie le ZIP lorsque module.json change sur main. Voir [DEVELOPMENT](docs/DEVELOPMENT.md) et [TESTING](docs/TESTING.md). Un test Node avec mocks ou une CI verte ne prouve pas une interaction Foundry réelle.

## Pendant et fin de session (obligatoire)

Pendant : respecter décisions, préserver l'existant, consigner nouvelle décision/erreur et risques, mettre à jour les documents liés au changement. À la fin :
1. Examiner diff et état Git ; exécuter les vérifications pertinentes si possible.
2. Actualiser STATUS et HANDOVER, même si la tâche est inachevée.
3. Mettre à jour MEMORY (connaissances durables), DECISIONS (ADR), KNOWN_ISSUES (incidents/résolution), ROADMAP (priorités), REQUIREMENTS et ARCHITECTURE (évolutions), CONVENTIONS/DEVELOPMENT/TESTING si pertinents.
4. Mettre à jour CHANGELOG lorsque pertinent. Conserver les décisions remplacées et anciennes entrées.
5. Donner un bilan honnête : modifié, vérifié (preuve), non vérifié, limites, prochaine étape, commit/release si réellement réalisés.

Le code décrit l'implémentation, REQUIREMENTS l'attendu ; toute divergence va dans KNOWN_ISSUES. Ne pas recopier des assertions périmées de l'[archive historique](docs/HISTORICAL_README.md).
