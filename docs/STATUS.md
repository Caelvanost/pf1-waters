# État du projet

Dernière mise à jour : 2026-12-06, restructuration documentaire. Version fonctionnelle **1.6.1**, branche distante **main**. Baseline de code : 2f51f6f99fe1c3c64f519af2d0acc06f541fe23e (24/11/2026). Le commit documentaire qui contient ce fichier est distinct ; son SHA est à lire avec git log.

## Vérifié

- [Release v1.6.1](https://github.com/Caelvanost/pf1-waters/releases/tag/v1.6.1) et asset pf1-waters-v1.6.1.zip présents le 06/12/2026 ; manifeste cohérent.
- [CI du commit fonctionnel](https://github.com/Caelvanost/pf1-waters/actions/runs/45434693745) : completed / success. CI v1.6.0 également success. Voir [TESTING](TESTING.md).
- Inventaire de référence : 19 modules .mjs, 15 suites Node, ressources fr/en, CSS, workflow. Aucun package npm ni compilation.
- Restructuration documentaire : AGENTS, docs, archive README et .gitignore ; runtime, tests, workflow et manifeste préservés (comparaison des blobs). Pas de nouveau tag fonctionnel. Voir le bilan des vérifications dans AUDIT.md.

## État par domaine

| Domaine | Implémentation au commit fonctionnel | Preuve / réserve |
|---|---|---|
| Registre corps / Regions / surfaces | Implémenté, IDs stables, fonds locaux, linkage/occlusion | Mocks ; usage ancien documenté ; migration legacy retirée |
| Posture, remous, flags, projectiles | Implémenté, marche au fond, flags, API | Mocks ; contrôles réels à rejouer |
| Vision/fog/rendu | Implémenté, portée/clarté 3D, rayons natifs et fog temporaire | Mocks ; interactions multi-observateurs et autres modules à vérifier |
| Bandes lumière | Implémenté ≤4, auto/custom, arrondi | Mocks ; diagnostics historiques, validation graphique actuelle non confirmée |
| Gestionnaire | Liste v1.5.4, correctif actions v1.6.1 | Bug Modifier signalé par utilisateur ; correctif publié, pas de retour jeu |
| Natation | Carte et DD, tentative jet natif, résultat, exemption pied/vitesse | Mocks ; appel PF1 réel et budget déplacement non vérifiés/partiels |
| Flottabilité | Cinq états, accélération, override/charge | Helpers testés ; règles extrêmes et déséquilibre/AoO manuels |
| Apnée | Barre, flags, consommation combat, cartes, noyade | 4 tests purs ; intégration Foundry et PV/mort à tester en priorité |
| Localisation | Français/anglais combat/apnée | Partielle ; anciens dialogues français |
| Documentation | Nouvelle structure, historique préservé | Maintenir à chaque session |

## Travaux interrompus / blocages

Dernier problème utilisateur : « Modifier » d'un corps d'eau existant ne déclenchait pas de fenêtre. v1.6.1 remplace clic simulé par data-action/this.close ; utilisateur n'a pas encore confirmé résolution. Dernière version fonctionnelle publiée n'est pas preuve d'installation dans monde.

Flottabilité extrême, identification fiable des usages réels PF1, gestion avancée des tests de CON en attente et i18n complète restent à traiter. Ne pas promettre RAW complet. Aucun test local exécuté pour audit documentaire ; DNS Git direct indisponible, accès distant par connecteur. Aucun accès aux modifications locales de l'utilisateur ni à mémoire Codex. Ces limites ne prouvent pas un arbre local propre.

## Prochaines actions

1. Vérifier v1.6.1 dans Foundry (MAN-01), récupérer diagnostic ciblé si bug persiste.
2. Sur monde de copie, valider jet Natation/CON et étapes de noyade, barre owners, limites de mort (MAN-06/08/09/10, R-02/03).
3. Rejouer lumière et perception en multiclient (MAN-04/05).
4. Prioriser R-05/06/07 après validation sources et API ; mettre à jour ADR/ISSUE/REQ.
5. Appliquer protocole [AGENTS](../AGENTS.md). Voir [HANDOVER](HANDOVER.md) et [ROADMAP](ROADMAP.md).

Ne pas publier une nouvelle version sur simple modification documentaire. Ne pas supposer que branche locale ou fichiers Codex correspondent à main.
