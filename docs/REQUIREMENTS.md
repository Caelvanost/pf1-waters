# Exigences fonctionnelles et techniques

Référentiel de l'attendu, non promesse que tout est validé. Origine : demandes du propriétaire, instructions de projet, choix approuvés dans les échanges et règles PF1 citées. Voir [STATUS](STATUS.md) pour l'état et [TESTING](TESTING.md) pour les preuves. Les approximations sont indiquées explicitement.

| ID | Exigence / critère d'acceptation | Référence |
|---|---|---|
| REQ-001 | Module autonome Foundry V13 + PF1 v11.11, pas de règle PF2/D&D, pas de dépendance obligatoire Levels. Installer via manifeste et ZIP de release. | ADR-001 |
| REQ-002 | Corps d'eau par scène avec ID stable, surface commune, plusieurs formes et fonds indépendants. Créer/modifier/supprimer ; refuser suppression si dépendants Regions/Tiles/Drawings. Un fond absent est illimité. | ADR-002 |
| REQ-003 | Menu racine inspiré de Levels : liste des corps existants, Modifier et Configurer profondeur de lumière à chaque ligne, suppression protégée, Nouveau corps d'eau et fermeture. Réouvrir liste après édition. | ADR-008 |
| REQ-004 | Tiles/Drawings représentent uniquement l'eau, sans physique. Synchroniser surface si activé ; désactiver occlusion de toiture uniquement pour Tiles liées et restaurer mode d'origine sans écraser un changement manuel. | ADR-002/003 |
| REQ-005 | Détecter hauteur physique et fond local, entrée à mi-hauteur uniquement depuis la surface en marche, sauf waterwalk=true. Ne pas forcer une téléportation depuis une autre hauteur. Vol reste un mode spécial. | ADR-003 |
| REQ-006 | État PF1 Nager tant qu'immergé sans pied, indépendant de movementAction ; remove au fond/hors eau. Si swim atteint fond, passer à walk et ne plus demander de Natation. Conserver apnée et visibilité si toujours immergé. | ADR-003/010 |
| REQ-007 | PNG de remous facultatif par région, aucun anneau procédural par défaut ; suit mouvement et taille, ratio 1.5 par défaut, derrière portrait. | ADR-003 |
| REQ-008 | Rendu indépendant de l'élévation physique ; pas de fantôme de token émergé, masquer le token entier (HUD inclus) hors portée. Respecter murs, vision native, hidden, fog, autres observateurs. | ADR-003/004 |
| REQ-009 | Cinq clartés, une seule sélection règle portée fixe et atténuation Beer-Lambert ; visibilité 3D plafonnée à la transparence, même en darkvision ; œil dans l'air garde vision native. | ADR-005 |
| REQ-010 | Fog sous-marin temporaire, jamais persistant ; afficher seulement vision actuelle, restaurer exploration antérieure à l'émersion. Aucun effacement de FogExploration. | ADR-004 |
| REQ-011 | Au plus 4 tranches d'obscurité natives par région physique assez profonde : 25/50/75/100 %, zéro sans région, aucune tranche vide. Seuils 1.50 m/5 ft, fond non arrondi. Réglages par corps : auto ou quatre seuils personnalisés. Régénérer seulement auxiliaires gérés ; ne pas modifier darkness globale ni éclairages réels. | ADR-006/007 |
| REQ-012 | Mesure de distance immergée d'un projectile 3D sans double comptage des chevauchements ; API pour autres modules ; ne pas inventer de règle d'attaque ici. | ADR-001 |
| REQ-013 | Agitation (pas encore dérive horizontale) : DD PF1 eau calme 10, agitée 15, très agitée 20, custom ou 0 désactivé. Test seulement en combat, au début du tour de nageur sans vitesse de nage et sans pied. Carte bouton Test de Natation, jet natif, aucun jet forcé. | ADR-009 |
| REQ-014 | Natation : succès permet progression, échec 1–4 pas de progression, échec ≥5 immersion selon règles ; vérifier exceptions RAW. Aucun nouveau jet au fond. Les cartes obsolètes ne doivent plus être utilisables. | ADR-009/010 |
| REQ-015 | Flottabilité selon Aquatic Adventures : cinq états, mouvement involontaire en fin de tour, 3/6/9 m (10/20/30 ft) par round, borné au fond/surface, arrêt par contrôle. Pas de mouvement automatique hors combat. Prendre en compte absence de test et flottabilités extrêmes ; détails réglementaires restant à compléter. | ADR-011 |
| REQ-016 | Flottabilité par encombrement PF1 calculé : léger/intermédiaire Coule, lourd/surcharge Coule rapidement, aquatique/vitesse de nage Neutre ; règle maison explicitement acceptée. Priorité override acteur, choix manuel token, auto ; anciens réglages manuels préservés. Recalcul à l'évolution inventaire/Force/effets et au tour. | ADR-012 |
| REQ-017 | Apnée : réserve 2 × CON effective (total), multiplicateur/bonus configurables ; exemptions respiratoires (aquatique, undead, construct, flags), aucune exemption par vitesse de nage seule. Marche au fond ne dispense pas de respirer. Reset quand respiration retrouvée. | ADR-013 |
| REQ-018 | Décompter seulement en combat, 1 par fin de tour immergé +1 par action simple/complexe, sans multiplier les messages de chat d'une même utilisation. Pas de supplément pour action de mouvement/rapide/libre. | ADR-013 |
| REQ-019 | Troisième barre d'air indépendante, bleue normale, orange ≤25 %, rouge à zéro, nombre restant/max, visible uniquement MJ et propriétaires du token. Disparaît quand respiration possible ; pas de remplacement des barres natives. | ADR-013 |
| REQ-020 | Réserve épuisée : test de Constitution DD10 puis +1 par round, via carte native ; échec : inconscient 0 PV, round suivant -1 PV mourant, troisième round mort après confirmation MJ. Ne pas restaurer PV lors du sauvetage. Ne pas tuer automatiquement. Cas d'inconscience/Constitution nulle/effets à vérifier. | ADR-013 |
| REQ-021 | Français et anglais pour les nouvelles interfaces, anglais hors français. Noms flottabilité sans préfixe du module. Pas de traduction des flags/IDs. | ADR-014 |
| REQ-022 | Autorité MJ/propriétaire, idempotence des opérations et absence de doublons de cartes/déplacement. Respect des données manuelles, pas de fuite des informations privées. | ADR-015 |
| REQ-023 | Versions installables vérifiées, tests et documentation à chaque évolution ; scripts complets à copier-coller, compatibilité appels de scripts PF1. Préserver Git et données ; aucune publication de secrets. | ADR-001/015/016 |

## Cas limites et refus explicites

- Ne pas réintroduire des dizaines de régions auxiliaires ni des shaders/overlays globaux comme solution principale à la lumière.
- Ne pas confondre portée de vision, visibilité du sprite, profondeur lumineuse et volume physique ; ne pas faire respirer automatiquement un nageur natif.
- Ne pas faire lancer un jet au joueur de manière involontaire, ni faire couler toute créature sur un échec léger sans règle applicable.
- Ne pas remplacer un jet natif par 1d20 brut sans gérer les modificateurs PF1. Ne pas utiliser un poids absolu pour l'encombrement.
- Ne pas effectuer de consommation d'air hors combat ; l'affichage et l'actualisation physique peuvent rester actifs hors combat.
- Pas de mort automatique : confirmation MJ requise même après trois rounds de noyade.
- Les règles RAW fines (nageurs natifs en conditions dangereuses, coûts de déplacement, déplacement contre flottabilité extrême, déséquilibre et AoO, cas d'apnée) restent à confronter à Aquatic Adventures/Manuel des joueurs. Le code actuel est une implémentation partielle ; ne pas présenter cette liste comme une garantie de conformité.

## Exigences non fonctionnelles

Limiter les écritures, pas de boucle de hooks, pas de fuite de sprites/tickers/patchs, protéger les données de scènes en cas de migration. Tester 1.5 m/5 ft, hauteurs et tailles, scènes avec plusieurs régions/clients, vieux flags, aucun combat, combat suspendu ou terminé, acteur lié/non lié. Les opérations différées doivent préserver l'identité du tour. Échapper les noms utilisateurs dans HTML. Pas de régression de la visibilité ou de la confidentialité. Voir [TESTING](TESTING.md).
