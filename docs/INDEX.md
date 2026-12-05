# Index documentaire

Point d'entrée utilisateur : [README](../README.md). Point d'entrée agent obligatoire : [AGENTS](../AGENTS.md).

| Document | Rôle | Quand le lire / actualiser |
|---|---|---|
| [STATUS](STATUS.md) | État vérifié, version, tests, travaux | Chaque session, avant et après |
| [HANDOVER](HANDOVER.md) | Passation opérationnelle | Chaque session, avant et après |
| [MEMORY](MEMORY.md) | Connaissances durables issues des échanges et diagnostics | Pour le contexte, après un apprentissage |
| [ARCHITECTURE](ARCHITECTURE.md) | Composants, données, API et cycle de vie | Avant de toucher un sous-système |
| [REQUIREMENTS](REQUIREMENTS.md) | Attendu métier, critères de validation | Avant une modification fonctionnelle |
| [DECISIONS](DECISIONS.md) | ADR historiques, alternatives et arbitrages | Avant un changement d'architecture |
| [KNOWN_ISSUES](KNOWN_ISSUES.md) | Bugs, risques et régressions | Avant de corriger ou publier |
| [ROADMAP](ROADMAP.md) | Priorités, demandes et suggestions | Quand le périmètre change |
| [CONVENTIONS](CONVENTIONS.md) | Règles de code, Git, UX, i18n | Avant toute édition |
| [DEVELOPMENT](DEVELOPMENT.md) | Installation, commandes, débogage, livraison | Nouvelle machine, nouvelle release |
| [TESTING](TESTING.md) | Stratégie, couverture, preuves et scénarios manuels | Avant validation |
| [AUDIT](AUDIT.md) | Inventaire et audit de référence du 06/12/2026 | État initial de la restructuration |
| [HISTORICAL_README](HISTORICAL_README.md) | Archive intégrale de l'ancien README, non normative | Recherche historique uniquement |
| [CHANGELOG](../CHANGELOG.md) | Historique des versions, entrées non publiées | À chaque changement significatif |

**Autorité des sources :** pour l'existant, lire le code et le manifeste au commit concerné ; pour l'attendu, lire REQUIREMENTS et ADR acceptés ; pour les preuves, TESTING/STATUS. La CI valide des tests, pas l'intégralité du jeu réel. Une hypothèse n'est pas un fait confirmé. Le registre d'issues relie ces sources en cas de divergence.

**Entretien :** liens relatifs, pas de duplication d'un contrat dans plusieurs documents ; préférer une référence à un ID REQ/ADR/ISSUE. Actualiser les documents qui changent, dater les observations et citer commits/symboles. Les états historiques restent conservés.
