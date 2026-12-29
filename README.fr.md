# ploc-skills

🌐 [English](README.md) | **Français**

[![Release](https://img.shields.io/github/v/release/PLOC-app/ploc-skills)](https://github.com/PLOC-app/ploc-skills/releases/latest)

Un skill qui aide un assistant IA à écrire des **scripts** et des **mini-apps** pour [PLOC](https://www.ploc.co),
l'application de gestion de cave à vins, avec le [SDK PLOC](https://github.com/PLOC-app/ploc-app-js-sdk).

Un seul skill, [`ploc`](skills/ploc/SKILL.md), couvre :

- **les scripts** : écrit, corrige et explique des scripts PLOC (25 exemples) ;
- **les mini-apps** : conçoit et crée une mini-app (modèle, règles d'interface, `ploc:name` / `ploc:icon`, liste d'icônes) ;
- **la référence du SDK** : catalogue de l'API, types TypeScript, modèle de données et erreurs courantes, communs aux deux.

Les fichiers du skill sont en anglais, mais vous pouvez faire vos demandes en français.

## Installer

### Option 1 : télécharger la dernière version (recommandé)

1. Téléchargez [`ploc.zip`](https://github.com/PLOC-app/ploc-skills/releases/latest/download/ploc.zip) (toujours la
   dernière version).
2. Décompressez-le : vous obtenez un dossier **`ploc`**.
3. Placez ce dossier dans le dossier des skills de votre outil (tableau ci-dessous).

Exemple pour Claude Code :

```bash
unzip ploc.zip -d ~/.claude/skills/
```

### Option 2 : avec git

```bash
git clone https://github.com/PLOC-app/ploc-skills.git
cp -R ploc-skills/skills/ploc ~/.claude/skills/
```

Pour mettre à jour, faites un `git pull` puis copiez à nouveau le dossier.

### Dossier des skills selon l'outil

| Outil | Dossier des skills |
|---|---|
| **Claude Code** (terminal, onglet « Code » de l'application de bureau) | `~/.claude/skills/` pour tous les projets, ou `.claude/skills/` dans un projet |
| **OpenAI Codex** | `.agents/skills/` dans votre projet (voir la [documentation de Codex](https://developers.openai.com/codex/skills)) |
| **Gemini CLI** | voir la [documentation des skills de Gemini CLI](https://geminicli.com/docs/cli/skills/) |
| **Claude chat** (claude.ai, onglet « Chat » de l'application de bureau) | importez `ploc.zip` tel quel dans les réglages, sans le décompresser |
| Autres outils compatibles avec `SKILL.md` | voir leur documentation : le format est le standard ouvert [Agent Skills](https://agentskills.io/) |

Ensuite, **démarrez une nouvelle session** : les skills sont chargés au démarrage d'une session.

## Utiliser

Demandez simplement ce que vous voulez, le skill est choisi d'après votre demande :

> Écris-moi un script PLOC qui liste mes vins rouges de plus de 5 ans.

> Crée une mini-app PLOC qui choisit un vin au hasard pour ce soir.

Dans Claude Code, vous pouvez aussi l'appeler par son nom : `/ploc ...`.

L'assistant écrit le code, il n'a pas accès à votre cave. Pour exécuter un script, collez-le dans l'éditeur de script de
PLOC. Une mini-app est une page web que vous hébergez en HTTPS et que vous ajoutez dans PLOC par son adresse.

Pour les outils qui ne gèrent pas les skills, donnez à l'assistant le contenu de [`AGENTS.md`](AGENTS.md) et des
fichiers qu'il cite.

## Contenu du dépôt

```
skills/ploc/
├── SKILL.md         point d'entrée : choisir entre script et mini-app
├── sdk/             GUIDE.md, catalog.json, sdk.d.ts, sdk-scripts.d.ts, reserved-names.txt, gotchas.md, data-model.md
├── script/          GUIDE.md, runtime.md, examples/*.js
└── miniapp/         GUIDE.md, structure.md, ui-guidelines.md, icons.md, icons/, template.html, examples/*.html
scripts/package.sh   crée dist/ploc.zip (avec la LICENSE)
AGENTS.md            instructions pour les outils qui le lisent à la place de SKILL.md
```

## Maintenance

- Dans `skills/ploc/sdk/`, `catalog.json`, `sdk.d.ts`, `sdk-scripts.d.ts` et `reserved-names.txt` sont des copies ou des
  extraits de fichiers de [ploc-app-js-sdk](https://github.com/PLOC-app/ploc-app-js-sdk) (`catalog/catalog.json`,
  `types/`). Ne les modifiez pas ici : ils sont mis à jour quand le SDK change (`sdkVersion` figure en haut du catalogue).
- Les icônes de `skills/ploc/miniapp/icons/` viennent de l'application PLOC. Mettez-les à jour en même temps que
  `miniapp/icons.md`.
- **Publier une version** : la version est l'unique ligne du fichier [`VERSION`](VERSION) (`X.Y.Z`).
  1. Incrémentez `VERSION` à la main dans votre pull request vers `main` (gestion sémantique de version : `X.Y.Z`).
  2. Le workflow `CI` valide le skill et **échoue si `VERSION` n'est pas strictement supérieure au tag de la dernière
     version publiée et à la `VERSION` de `main`** ([`scripts/check-version.sh`](scripts/check-version.sh)).
  3. Quand la pull request est fusionnée, le workflow `Release` crée le tag et une release GitHub avec `ploc.zip`.
- En local : `scripts/validate.sh` vérifie le dépôt, `scripts/package.sh` crée `dist/ploc.zip`.
- Dans les réglages GitHub, protégez `main` et rendez la vérification `CI` obligatoire, pour qu'un échec bloque la fusion.

## Licence

Voir [LICENSE](LICENSE).
