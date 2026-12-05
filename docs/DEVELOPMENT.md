# Développement et livraison

## Environnement minimal

- Git, Node.js récent avec ESM et node:test ; version exacte du runner non épinglée. Nouvelle machine : version LTS maintenue et consigner node --version.
- Foundry VTT 13, Pathfinder 1 v11.11 (instance de diagnostic V13.351). Licence et installation Foundry à la charge du développeur ; non redistribuées.
- Bash, zip, Python 3, éventuellement GitHub CLI pour reproduire workflow. Aucun npm install, package.json, bundler ou compilateur.
- Accès GitHub si autorisé à écrire ; ne pas exporter/copier de secrets. Droits sur autres dépôts distincts.

```sh
git clone https://github.com/Caelvanost/pf1-waters.git
cd pf1-waters
git status --short --branch
git log -5 --oneline
git diff
git diff --cached
node --version
```

Lire [AGENTS](../AGENTS.md) et [HANDOVER](HANDOVER.md). Si changements locaux, préserver et comprendre leur objectif, ne pas reset/clean/stash sans raison et autorisation. Si seul un connecteur Git distant est disponible, vérifier HEAD distant et blobs ; signaler l'impossibilité d'inspecter worktree.

## Exécuter dans Foundry

Installer via manifeste public ou copier fichiers d'exécution dans Data/modules/pf1-waters d'une installation de développement, sans ajouter Data/ au dépôt. Copie de monde de test recommandée ; éviter les personnages réels pour la noyade. Activer dans monde PF1 11.11, recharger tous les clients après modification (Ctrl+F5 si cache). Vérifier game.modules.get("pf1-waters").version, game.version et game.system.version.

Pas de service de développement séparé. Le ZIP contient module.json, scripts, lang, styles, README.md, CHANGELOG.md ; docs/ et AGENTS.md sont destinés au dépôt de développement, pas à l'archive runtime actuelle.

## Débogage

En console Foundry (F12), avec token sélectionné, lire état et données utiles ; éviter la copie brute d'actor.flags ou UUID de campagne.

```js
const token = canvas.tokens.controlled[0];
const actor = token?.actor;
const api = game.modules.get("pf1-waters")?.api;
console.log({
  foundry: game.version, pf1: game.system.version,
  waters: game.modules.get("pf1-waters")?.version,
  pixi: globalThis.PIXI?.VERSION,
  constitution: actor?.system.abilities.con.total,
  encumbrance: actor?.system.attributes.encumbrance,
  swim: actor?.system.attributes.speed.swim,
  subtypes: actor?.system.traits.creatureSubtypes?.names,
  state: api?.getTokenWaterState(token),
  breath: token?.document.getFlag("pf1-waters", "breath")
});
```

Éclairage : api.waterDepthBandDiagnostics(), api.waterVisionDiagnostics(), api.waterFogDiagnostics(), api.getSceneWaterBodies(), api.nativeWaterDarknessDiagnostics(), api.waterLightingDiagnostics(). Les deux derniers exposent aussi des chemins historiques : ne pas appeler les refresh dynamiques legacy en production sans raison. Examiner shapes, élévations, behaviors, flags générés et global illumination. Diagnostics antérieurs : [MEMORY](MEMORY.md).

Diagnostic limité d'activation, seulement pendant la reproduction :

```js
globalThis.pf1WatersDiagnosticHook = Hooks.on("createChatMessage", message => {
  if (message.type !== "action") return;
  const itemId = message.system?.item?.id;
  const actionId = message.system?.action?.id;
  const doc = canvas.scene?.tokens?.get(message.speaker?.token);
  const item = doc?.actor?.items?.get(itemId);
  const actions = item?.actions ?? item?.system?.actions;
  const action = actions?.get?.(actionId) ?? (Array.isArray(actions) ? actions.find(a => (a.id ?? a._id) === actionId) : undefined);
  console.log("Activation diagnostic", {
    type: message.type, activation: action?.activation?.type ?? action?.system?.activation?.type,
    itemActivation: item?.system?.activation?.type,
    hasAction: !!action, rootRollCount: message.rolls?.length
  });
});
```
Après test :
```js
Hooks.off("createChatMessage", globalThis.pf1WatersDiagnosticHook);
delete globalThis.pf1WatersDiagnosticHook;
```
Si retour de jet inconnu, inspecter rollSkill/rollAbilityTest et modèle des messages du système exact ; ne pas remplacer silencieusement par d20 brut. Ne pas déclencher deux fois un jet en testant une carte. Anonymiser diagnostics avant stockage.

## Tests et packaging

Voir [TESTING](TESTING.md). Commandes CI :
```sh
for script in scripts/*.mjs; do node --check "$script" || exit 1; done
node --test tests/*.test.mjs
node -e 'for(const p of ["module.json","lang/fr.json","lang/en.json"]) JSON.parse(require("node:fs").readFileSync(p,"utf8"))'
git diff --check
```

Packaging local sans publier :
```sh
version=$(node -p 'require("./module.json").version')
mkdir -p dist
zip -q -r "dist/pf1-waters-v${version}.zip" module.json scripts lang styles README.md CHANGELOG.md
unzip -t "dist/pf1-waters-v${version}.zip"
```
ZIP avec module.json à la racine. Ne pas embarquer diagnostics, credentials, tests, données Foundry ou fichiers d'agent.

## Release fonctionnelle autorisée

1. Vérifier code/test/doc et statut. Mettre à jour version + download de [module.json](../module.json) ; le manifest reste l'URL raw main.
2. Actualiser occurrences de version et notes dans [.github/workflows/publish-release.yml](../.github/workflows/publish-release.yml) (figées à 1.6.1), changelog, STATUS, HANDOVER. Préserver URLs et compatibilité.
3. Vérifier diff, commit et push autorisés, pas de force. Workflow déclenché sur changement module.json sur main ou workflow_dispatch, permissions contents:write et concurrence sérialisée. Syntaxe, tests Node et JSON, identité manifeste, ZIP, puis gh release create/upload.
4. Vérifier conclusion du run exact (head SHA), tag, asset ZIP et URL, idéalement télécharger/tester ZIP et installer sur monde de test. Manifest seul n'est pas release.
5. Le workflow peut écraser un asset par --clobber si tag existe : éviter lancement manuel sur tag publié sans autorisation et justification.
6. Supprimer uniquement branches développement inutiles, intégrées et autorisées. Vérifier liste avant de supprimer.
7. Actualiser passation et documenter tests réels restants.

Documentation seule : pas de changement module.json, pas de publication de module et pas de déclenchement workflow. Ne pas confondre absence de nouveau run et échec. La mémoire est dans Git, pas nécessairement dans ZIP Foundry.

## Références techniques

- [Manifeste](../module.json), [architecture](ARCHITECTURE.md), [conventions](CONVENTIONS.md), [exigences](REQUIREMENTS.md).
- API Foundry : https://foundryvtt.com/api/ (vérifier version 13 et classes effectives du build). Code système PF1 installé, pas branche latest arbitraire.
- Règles PF1 : Manuel des joueurs (Natation, suffocation/noyade), pathfinder-fr.org ; Aquatic Adventures (flottabilité/conditions aquatiques, p.42–45 mentionnées dans échanges). Vérifier source exacte et cas particulier avant changement métier. Pas d'ouvrage complet ni de code propriétaire Foundry reproduit ici.
