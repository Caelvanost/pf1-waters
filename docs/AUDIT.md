# Audit de référence — 2026-12-06

Périmètre : dépôt public Caelvanost/pf1-waters, branche distante main, avant restructuration. Référence immuable : [2f51f6f](https://github.com/Caelvanost/pf1-waters/commit/2f51f6f99fe1c3c64f519af2d0acc06f541fe23e), arbre Git 1b02573e28514c8f9e5d4b54a852418ea5048395.

## Sources et limites

- Inventaire de l'arbre distant, code, fichiers de langue, manifeste, workflow, tests et historique README/changelog récupérés via GitHub. Historique de commits publié du 22 au 24 novembre 2026 (consultation jusqu'à 100 entrées), releases récentes et CI.
- Historique visible des échanges PF1 Waters, instructions du projet Skull & Shackles, diagnostics utilisateur de Foundry/PF1 et comptes rendus de tentatives de rendu. Ils ne constituent pas une validation indépendante de tous les résultats annoncés.
- Pas d'accès à la mémoire interne non exposée de ChatGPT, aux sessions/mémoires locales Codex, à .codex, à la machine utilisateur, au monde Foundry réel, ni à ses changements locaux. Le runtime de travail ne contient pas de clone ; une tentative de git ls-remote a échoué faute de résolution DNS. Le dépôt distant a été consulté par connecteur GitHub.
- Les ouvrages Pathfinder 1 du projet et le supplément Aquatic Adventures sont des références métier à consulter lors de corrections réglementaires ; cet audit documentaire n'est pas une nouvelle vérification intégrale de leurs textes. Ne pas republier ces PDF ni les diagnostics bruts (UUID, noms de personnages, journaux de campagne, données non nécessaires).
- Aucun test local exécuté pour cet audit. Les résultats CI historiques sont vérifiés séparément dans [TESTING](TESTING.md).

## Inventaire initial

```
.github/workflows/publish-release.yml
README.md
CHANGELOG.md
module.json
lang/{en,fr}.json
scripts/   (19 fichiers .mjs)
styles/pf1-waters.css
tests/     (15 fichiers *.test.mjs)
```

Pas de AGENTS.md, docs/, .gitignore, package.json, lockfile, LICENSE explicite, ou pipeline séparé de vérification documentaire. Aucune branche de développement à nettoyer n'a été identifiée dans les résultats précédents ; vérifier de nouveau au moment d'une suppression. Pas de source compilée ni paquet binaire suivi dans l'arbre de référence.

## Architecture et fonctionnalités

L'organisation par module est pertinente : registre/scènes, géométrie, mouvement, visuels, vision/fog, optique/éclairage, combat/apnée, API et orchestration. Voir la cartographie exhaustive dans [ARCHITECTURE](ARCHITECTURE.md). Le manifeste déclare Foundry 13, PF1 minimum 11.0/vérifié 11.11, langues fr/en, point d'entrée scripts/main.mjs. Aucune dépendance JS externe déclarée : Foundry fournit son moteur, PIXI et ses globals. La version Node du runner n'est pas épinglée. Les autres modules du projet sont des intégrations possibles, non des dépendances obligatoires.

État fonctionnel : [STATUS](STATUS.md) ; écarts et risques : [KNOWN_ISSUES](KNOWN_ISSUES.md). Les fonctionnalités récentes ont été implémentées et publiées, mais les mocks ne valident pas le rendu, les hooks de dialogue réels, la compatibilité des jets et l'intégration multiclient. Le bug Modifier signalé en 1.6.0 a un correctif 1.6.1 non confirmé en instance réelle.

## Documentation existante et dette

- README historique : accumule des sections contradictoires de v1.0 à v1.6.1. Titre ancien v1.4.29, affirmations de migration et de rendu dépassées, anciennes courbes lumineuses, anciens caps de vision. Sauvegarde intégrale dans [HISTORICAL_README](HISTORICAL_README.md).
- CHANGELOG : long historique existant, français/anglais, granularité variable. Préserver toutes les entrées, ajouter seulement des notes nouvelles.
- Code historique : water-global-light.mjs et portions de water-native-darkness.mjs/water-vision.mjs restent exportées et testées, mais leurs hooks dynamiques ne sont plus enregistrés dans main.mjs. Ne pas supprimer arbitrairement ces fonctions. MAX_BANDS=40, commentaires opt-in/OVERRIDE et helpers non nécessaires au plan à quatre tranches sont des candidats de nettoyage, pas la règle actuelle.
- Les anciennes descriptions de compatibilité de flags sont incompatibles avec la lecture exclusive du registre à partir de v1.4.20 ; pas de migration automatique garantie dans le code actuel.
- i18n partielle, chaînes hardcodées et dictionnaires fr/en dupliqués ; identifiants de versions figés dans le workflow, plusieurs garde-fous asynchrones locaux, risque de courses multiclients. Tests sans environnement Foundry. Voir les issues.
- Pas de preuve de droits/licence des ressources externes : ne rien ajouter de tiers sans vérifier.

## Mesures de conservation

Réorganisation documentaire uniquement : README de synthèse, ancien README archivé, CHANGELOG conservé et complété, nouveaux documents et .gitignore. Aucun changement de code, de données de jeu, du manifeste, du workflow ni des tests. Aucune suppression de source, de branche ou de release. Vérifier le diff par comparaison des blobs Git, les liens relatifs des documents nouveaux, et préserver le texte historique. Pas de version fonctionnelle nouvelle pour cet audit.

## Résultats des contrôles documentaires de la restructuration

Comparaison des arbres Git : 16 fichiers ajoutés, 2 fichiers modifiés (README et CHANGELOG), 0 suppression ; 40 blobs existants strictement inchangés, dont tous les scripts, tests, langues, styles, manifeste et workflow. Les suffixes de l'archive README et du nouveau changelog correspondent exactement au contenu antérieur récupéré. Les 207 liens Markdown relatifs pointent vers des chemins présents dans l'arbre ; aucun chemin manquant. Recherche indicative de motifs de clés privées et jetons usuels dans les Markdown : aucun motif détecté (ne remplace pas un audit de secrets exhaustif). Les tests CI de la version fonctionnelle sont confirmés ; aucun test Node ou Foundry n'a été réexécuté dans cet environnement. Un arbre préparatoire basé sur v1.6.0 a été écarté avant publication : les comparaisons ont protégé les quatre fichiers techniques modifiés en v1.6.1. La restructuration est basée sur le véritable arbre de v1.6.1.
