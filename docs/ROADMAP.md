# Feuille de route

État 06/12/2026. Distinguer demandes explicites et suggestions. Priorités proposées d'après gravité et dépendances ; le propriétaire peut les modifier. Voir [REQUIREMENTS](REQUIREMENTS.md) et [KNOWN_ISSUES](KNOWN_ISSUES.md).

## Court terme — stabiliser v1.6.x

| ID | Origine / priorité | Tâche et critère de validation |
|---|---|---|
| R-01 | Demande explicite, P1 | Vérifier correctif Modifier v1.6.1 dans Foundry (MAN-01) ; si encore bloqué, inspecter DialogV2 réel, tester clic ligne/close/annulation. Dépend du ZIP installé. |
| R-02 | Demande explicite, P1 | Vérifier carte Natation et Constitution avec PF1 v11.11, retours natifs, propriétaire/non-owner, modes de jet. Aucun jet double. MAN-06/10, ISSUE-006. |
| R-03 | Demande explicite, P0 | Valider barre d'air GM+owner, cycles d'apnée et noyade avec confirmation, sur monde de copie. Reproduire ISSUE-009 avant d'automatiser plus loin ; garantir absence de mort sans confirmation et de double écriture. Dépend de R-02. |
| R-04 | Demande explicite, P1 | Valider 4 bandes natives et visibilité/fog réelle, deux observateurs, clartés et profondeurs. MAN-04/05, ISSUE-003. |
| R-05 | Demande explicite, P1 | Achever système officiel de flottabilité : vérifier pages pertinentes Aquatic Adventures (et Natation du Manuel), établir conditions exactes extrêmes, DD, mouvement, déséquilibre, AoO, actions et exceptions des nageurs. Corriger après validation RAW. Dépend de R-02/04 et source fiable. |
| R-06 | Demande explicite + dette, P1 | Identifier un identifiant unique d'utilisation PF1 (plutôt que item/action par tour), distinguer actions simples/complexes et attaque à outrance ; éviter doublons et traiter usages répétés réels. Vérifier message sans activation. ISSUE-007/017, MAN-08. |
| R-07 | Suggestion technique, P1 | Durcir transitions et permissions : GM principal pour bandes et combat, clés persistantes de tour, reprise reload, changements GM, combats arrêtés et cartes périmées, source et authenticité résultat natif. MAN-11, ISSUE-008/009/018. |

## Moyen terme — maintenabilité

| ID | Origine / priorité | Tâche et critère |
|---|---|---|
| R-08 | Exigence i18n existante, P2 | Traduire anciennes UI françaises, harmoniser lang et tables embarquées ; test fr/en/tiers, préserver IDs. |
| R-09 | Suggestion, P2 | Nettoyer commentaires obsolètes et imports inutilisés, cartographier consommateurs API legacy, déprécier/retirer seulement après preuve et migration. Pas de réactivation parallèle d'anciennes techniques. |
| R-10 | Suggestion, P1 | Tests de bout en bout mock combat/apnée avec horloge/queues/droits, tests visuels manuels reproductibles ; couvrir stades et sauvegarde mondes. |
| R-11 | Suggestion, P2 | Workflow version-agnostique à partir de module.json, épingler Node et éviter republication involontaire ; séparer CI et publication, contrôle liens Markdown docs-only. Aucun changement dans audit actuel. |
| R-12 | Suggestion, P2 | Interface MJ d'ajustement réserve et reprise test en attente ; diagnostics publics pour breathStatus et buoyancy en lecture si utiles ; décider API stable avec tests. |
| R-13 | Suggestion, P2 | Flags à sources multiples (buffs), priorités et retour état précédent ; tester empilements et retrait effet. |

## Long terme — à discuter, non engagé

- Dérive horizontale du courant (direction/vitesse), distinction agitation vs courant ; pas demandée pour l'instant, DD est la seule propriété implémentée.
- Modèles plus détaillés de densité/équipement et flottabilité ; approximation actuelle acceptée. Pression, froid, fatigue, autres règles de milieu : suggestions seulement, vérifier RAW et demander validation.
- Décompte temporel hors combat : explicitement non souhaité dans périmètre actuel, ne pas l'activer sans changement d'exigence.
- Licence/modalités de contribution à clarifier avant réutilisation/distribution par tiers.

## Abandonné/remplacé

Des dizaines de bandes (jusqu'à 40), modification globale darkness ou locale du DataModel/shaders en guise de solution principale, overlay noir seul, caps anciens dépendant de profondeur ou absence de limite intra-région, menu déroulant opération/corps, anneau par défaut et déplacement d'élévation à des fins d'art. Voir ADR-003 à ADR-008 pour les raisons. Ne pas rouvrir sans justification documentée.
