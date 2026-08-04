# CinéLume — déploiement sur le web

Ce dossier contient une version de CinéLume prête à héberger sur ton propre domaine, via **Vercel** (gratuit pour ce type de projet).

## Contenu

- `index.html` — l'application (page unique)
- `api/recommend.js` — une petite fonction serveur qui appelle l'API Anthropic à ta place, pour que ta clé API ne soit jamais visible dans le navigateur
- `package.json` — fichier minimal requis par Vercel

## Étapes de déploiement (Vercel)

1. **Crée un compte** sur [vercel.com](https://vercel.com) (gratuit, connexion possible via GitHub).

2. **Mets ce dossier sur GitHub** :
   - Crée un nouveau dépôt (repository) sur GitHub
   - Ajoute ces 4 fichiers dedans (via l'interface web de GitHub, glisser-déposer suffit)

3. **Importe le projet sur Vercel** :
   - Sur vercel.com → "Add New" → "Project" → sélectionne ton dépôt GitHub

4. **Ajoute ta clé API Anthropic** :
   - Récupère une clé sur [console.anthropic.com](https://console.anthropic.com) (section API Keys)
   - Dans Vercel : Project Settings → Environment Variables
   - Ajoute une variable nommée exactement `ANTHROPIC_API_KEY` avec ta clé comme valeur

5. **Déploie** : clique sur "Deploy". Vercel te donne une URL du type `cinelume.vercel.app` en 1-2 minutes.

6. **(Optionnel) Domaine personnalisé** : dans Project Settings → Domains, tu peux relier un nom de domaine que tu possèdes (ex: `cinelume.fr`).

## Ce qui a changé par rapport à la version Claude

- Les recommandations passent désormais par `api/recommend.js` (ta clé API reste secrète côté serveur), au lieu d'un appel direct depuis le navigateur.
- Les favoris sont sauvegardés avec `localStorage` : ils restent stockés **dans ce navigateur précis**, pas sur un serveur. Si tu veux que les favoris suivent l'utilisateur sur plusieurs appareils, il faudrait ajouter une vraie base de données (ex: Supabase, Firebase) — je peux t'aider si besoin.

## Coûts

- Hébergement Vercel : gratuit pour ce niveau de trafic.
- API Anthropic : facturée à l'usage (quelques centimes par génération de recommandations). Tu peux définir un plafond de dépenses dans la console Anthropic.
