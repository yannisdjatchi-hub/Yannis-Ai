# Guide : mettre ton IA en ligne (100% gratuit, sans carte bancaire)

Ce projet utilise l'API **Google Gemini**, gratuite et sans carte bancaire requise. Voici les étapes, dans l'ordre.

---

## 1. Créer ta clé API Google Gemini (gratuit)

1. Va sur **https://aistudio.google.com**
2. Connecte-toi avec un compte Google (Gmail)
3. Clique sur **Get API key** (ou "Obtenir une clé API")
4. Clique sur **Create API key**
5. Copie la clé (elle ressemble à `AIzaSy...`) et garde-la de côté

Pas de carte bancaire, pas de paiement. Tu as une limite quotidienne gratuite (qui se réinitialise chaque jour), largement suffisante pour un usage normal.

⚠️ **Ne mets jamais cette clé directement dans le code visible du site.** C'est pour ça qu'on a un backend (`api/chat.js`) — la clé reste secrète sur le serveur.

---

## 2. Mettre le code sur GitHub

Tu as déjà ton compte GitHub. Maintenant :

1. Va sur **https://github.com** → clique sur **New** (nouveau repository)
2. Donne-lui un nom (ex: `mon-ia`), clique sur **Create repository**
3. Sur ton ordinateur, dans le dossier du projet, lance ces commandes une par une :

```bash
git init
git add .
git commit -m "premier commit"
git branch -M main
git remote add origin https://github.com/TON_NOM/mon-ia.git
git push -u origin main
```

(Remplace `TON_NOM` par ton vrai nom d'utilisateur GitHub.)

Si tu n'as pas `git` installé sur ton ordinateur, dis-le-moi, on trouvera une autre méthode (upload direct via l'interface web de GitHub).

---

## 3. Déployer sur Vercel (gratuit)

1. Va sur **https://vercel.com**
2. Clique sur **Sign up** → choisis **Continue with GitHub**
3. Une fois connecté, clique sur **Add New → Project**
4. Choisis ton repository `mon-ia`
5. Vercel détecte automatiquement Vite — laisse les réglages par défaut
6. **Avant de cliquer sur Deploy**, ouvre la section **Environment Variables** et ajoute :
   - **Name** : `GEMINI_API_KEY`
   - **Value** : ta clé `AIzaSy...`
7. Clique sur **Deploy**

Après 1-2 minutes, Vercel te donne un lien du type `https://mon-ia.vercel.app`. C'est ton IA, en ligne, accessible par n'importe qui avec ce lien — gratuitement.

---

## 4. Tester

Ouvre le lien, écris un message. Si tu vois une erreur :
- Vérifie que `GEMINI_API_KEY` est bien configurée sur Vercel (Settings → Environment Variables)
- Vérifie que ta clé est active sur aistudio.google.com
- Si tu as dépassé la limite quotidienne gratuite, attends le lendemain (ça se réinitialise)

---

## Les limites du gratuit (à savoir)

- **Limite de requêtes par jour** partagée entre tous les visiteurs de ton site (puisque c'est ta clé). Si beaucoup de monde l'utilise le même jour, ça peut bloquer temporairement.
- Le modèle (Gemini 2.5 Flash) est rapide et compétent, mais pas exactement la même IA que Claude — les réponses auront un style différent.
- Pas de carte bancaire, donc zéro risque de facture surprise.

Si plus tard ton projet grandit et que tu veux plus de capacité, tu pourras toujours ajouter une clé Anthropic payante en complément.

---

Dis-moi à quelle étape tu es, je t'accompagne.
