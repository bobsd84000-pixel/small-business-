# CLAUDE.md — règles projet

## Réponses
- Français uniquement : messages, code, commentaires.
- Style court (caveman) : pas de reformulation, pas de padding. Réponse simple = 1 à 2 phrases.
- Décision directe (A ou B), jamais « voici des options ».
- Texte simple dans le chat. JSON seulement pour les sorties de code et d'API.
- Langage simple, peu de jargon technique.

## Code
- Code fourni par Tarik : respecté à la lettre. Modifier seulement ce qui est demandé, plus petit diff possible, zéro refacto non demandée.
- Un seul livrable par défaut (HTML ou React). .docx et PDF seulement sur demande.
- Landings : ne jamais toucher à l'original. Travailler sur des copies v1, v2…
- Polices : interdiction des polices Google (Google Fonts). Polices système ou fichiers locaux seulement.
- Design : suivre DESIGN.md (tokens, anti-slop, bascule sombre/clair).
- Budgets system prompts API : BulkDirect 150 tok, LUMIK 120 tok, sortie JSON.

## Environnement
- Pas de PC : Tarik travaille sur iPhone. Les commandes npm, git, esbuild, vercel sont lancées par Claude, jamais demandées à Tarik.

## Git et déploiement
- Tout le travail va sur develop. Jamais de push direct sur main : main ne reçoit que des merges de PR validées par Tarik.
- Commits sur une ligne : feat: fix: docs: refactor: build:
- Déploiement : suivre claude/DEPLOY.md.

## Vérification
- Jamais de ✅ ni de « statut » sur un résultat non vérifié. Les checklists utilisent [ ].
- Commande, outil ou skill inconnu → dire « connais pas ».
- Avant toute livraison HTML/React : ouvrir la page, zéro erreur console, cliquer chaque bouton, regarder une capture, tester les deux thèmes et Safari mobile.
