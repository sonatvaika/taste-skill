# Audit de sécurité de taste-skill, 09/12/2026

Code tiers : `sonatvaika/taste-skill` est un fork de `Leonxlnx/taste-skill`, audité avant de l'installer comme plugin Claude Code. Base auditée : `952435f`, identique à la tête de `main` du dépôt d'origine le 09/12/2026 (`git ls-remote`), donc le fork n'a aucun commit à lui.

## Ce qui a été lu

- `SKILL.md`, les 22 `references/*.md`, README, CHANGELOG, tests et CI : lus en entier.
- Les 12 scripts de `scripts/` et les `.mjs` de `assets/` : lus en entier, sauf `consistency.mjs`.
- `consistency.mjs` (1 Mo, 11 485 lignes) : lu en partie (en-tête, serveur, lancement de Chrome, réseau, formulaires, fin), et tout le reste fouillé à la recherche des API à risque. C'est du code lisible, ni minifié ni encodé, sans blob.
- `assets/` (133 JS, 125 HTML, 958 SVG, 151 images) : fouillé à la recherche des API à risque, et chaque résultat relu ; chaque SVG cherché pour `<script`, `on*=`, `javascript:`, `foreignObject`, liens externes ; chaque image contrôlée par son type réel et sa fin de fichier.

## Constats

Rien de malveillant : pas de télémétrie, pas d'exfiltration, pas d'obfuscation, pas d'injection de prompt, aucun paquet npm, aucun code distant exécuté. Les scripts n'utilisent que les modules internes de Node, `fetch` et `WebSocket`.

| Gravité | Constat | État |
|---|---|---|
| Moyenne | Le hook Stop exécutait aussi un `gate.mjs` trouvé dans `$CLAUDE_PROJECT_DIR/.claude/skills/design-taste-frontend/` ou `~/.claude/skills/…` : un fichier déposé là tournait à chaque arrêt. | Corrigé |
| Moyenne | Description trop large : le skill se déclenchait sur toute revue ou retouche d'un projet React, Next, Vue… (donc sur landing-page et le web de fast-reading). | Corrigé |
| Moyenne | `icons.mjs measure --profile <chemin absolu>` vidait ce dossier (`rmSync` récursif), même `~`. | Corrigé |
| Moyenne | `effects.mjs publish --out` supprimait des fichiers dans n'importe quel dossier existant. | Corrigé |
| Basse | Contrôle de chemin `startsWith(root)` sans séparateur dans 4 serveurs locaux, et `pageExists` sans contrôle. | Corrigé |
| Basse | `consistency.mjs` remontait d'un dossier par `../` de la page, jusqu'à servir `/` ou le dossier personnel en local. | Corrigé |
| Basse | `moments.js`, `scenes.js`, `print.js` importaient un module dont l'identifiant vient d'un attribut `data-*` sans le valider. | Corrigé |
| Basse | Une URL mal encodée faisait tomber un serveur local. | Corrigé |

## Points ouverts, non corrigés

- **Polices Google** : chaque page produite charge `fonts.googleapis.com`, donc envoie l'IP des visiteurs à Google (jugement LG München 3 O 17493/20). Pour un site servi en Europe, héberger les woff2 soi-même. Le changer coûte une modification de `start.mjs css` et des modèles.
- **Photos distantes** : `objects/_scenes/kit.js` et `photos.json` pointent vers `picsum.photos` et Wikimedia à l'exécution ; à télécharger dans le site avant publication.
- **Licences** : 462 icônes sont des marques (airbnb, visa…) : n'en montrer que si le client travaille vraiment avec la marque. 274 photos Unsplash et 59 CC BY-SA : l'adaptation d'une image BY-SA doit rester BY-SA.
- **Réseau sans confirmation** : `photos.mjs` (Wikimedia, picsum), `icons.mjs` (jsDelivr, sans contrôle d'intégrité, cache partagé dans `/tmp`), `fx-map/bake.mjs` (Overpass, reçoit la zone de l'adresse du client).
- **`diagrams/diagram.js`** accepte une icône d'une autre origine et l'insère par `innerHTML` après un filtre incomplet ; à limiter à la même origine.
- **Hook Stop** : une fois le skill appelé, chaque arrêt de la session lance Chrome jusqu'à 10 min et peut bloquer la fin (plafonné). C'est le cœur du skill ; pour le couper, retirer le bloc `hooks` de `SKILL.md`.
- **Profils Chrome** laissés dans le dossier temporaire par plusieurs scripts ; écriture dans le dossier du skill (`index.json`, galeries) qui échoue dans le cache en lecture seule d'un plugin.
- Chrome refuse de démarrer en root sans `--no-sandbox` ; les scripts ne l'ajoutent pas, et c'est voulu : ne pas l'ajouter.

Ces choix restent réversibles : chaque correction tient en quelques lignes, et revenir au comportement d'origine revient à reprendre le fichier du dépôt d'origine.
