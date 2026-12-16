# RAG_App

## TP — Interroger le support GIA

Créez une application RAG qui répond aux questions des participants à partir du support GIA du dossier `data/`. Le [support GIA de Paris du 14 au 16 décembre 2026](data/GIA_Paris_14-16_decembre_2026.pdf) est inclus dans le dépôt.

### 1. Cadrer le besoin

Dans le chat de Copilot du Codespace, commencez par cette demande.

> Applique le skill [besoin-vers-specification](.github/skills/besoin-vers-specification/SKILL.md). Je souhaite créer une application RAG pour interroger en français le support GIA du dossier data. Les réponses doivent citer leurs pages et signaler quand le support ne permet pas de répondre. Clarifie mon besoin en cinq questions maximum, validation comprise.

### 2. Développer après validation

> Lis specifications.md et développe l’application dans ce Codespace. Conserve le numéro de page lors du découpage du PDF. Affiche les extraits retrouvés et leurs références. Applique le skill [frontend-design](.github/skills/frontend-design/SKILL.md) pour concevoir l’interface. Documente les dépendances, la configuration et le lancement. Si une clé est nécessaire, utilise un secret Codespaces.

### 3. Vérifier les réponses

- Demandez « Quel est le titre de la formation ? » et vérifiez la réponse page 1.
- Posez une question sur le RAG et comparez la réponse aux passages cités.
- Demandez une information absente du document, par exemple le menu du déjeuner de la formation. Vérifiez que l’application signale cette absence sans inventer de réponse.
