# 🏆 GUIDE D'INSTALLATION — ProBet Live
## Ton site de paris sportifs en ligne en 15 minutes

---

## 📋 CE QU'ON VA FAIRE

1. Créer un compte GitHub (stocker le code)
2. Mettre le code sur GitHub
3. Connecter Vercel (mettre en ligne automatiquement)
4. Accéder à ton site via une URL !

**Temps estimé : 15 minutes**
**Coût : 100% GRATUIT**

---

## ÉTAPE 1 — Créer un compte GitHub

1. Va sur **https://github.com**
2. Clique sur **"Sign up"** (en haut à droite)
3. Entre ton email, un mot de passe, un pseudo
4. Valide ton email (GitHub t'envoie un code)
5. ✅ Tu as un compte GitHub !

---

## ÉTAPE 2 — Créer un nouveau dépôt (projet)

1. Une fois connecté sur GitHub, clique sur le bouton **"+"** en haut à droite
2. Sélectionne **"New repository"**
3. Dans "Repository name", tape : `probet`
4. Laisse tout le reste par défaut
5. Clique sur **"Create repository"** (bouton vert)
6. ✅ Ton projet est créé !

---

## ÉTAPE 3 — Uploader les fichiers

Sur la page de ton dépôt vide, tu vas voir un lien **"uploading an existing file"**. Clique dessus.

Tu dois uploader ces fichiers dans le bon ordre :

### Fichier 1 : vercel.json
- Clique "choose your files"
- Sélectionne le fichier `vercel.json`
- Clique **"Commit changes"** (bouton vert en bas)

### Fichier 2 : Créer le dossier public/index.html
- Clique **"Add file" > "Create new file"**
- Dans le champ du nom, tape : `public/index.html`
  (GitHub créera le dossier automatiquement)
- Copie-colle le contenu du fichier `index.html` dans la zone de texte
- Clique **"Commit new file"**

### Fichier 3 : Créer le dossier api/data.js
- Clique **"Add file" > "Create new file"**
- Dans le champ du nom, tape : `api/data.js`
- Copie-colle le contenu du fichier `data.js`
- Clique **"Commit new file"**

✅ Tes 3 fichiers sont sur GitHub !

---

## ÉTAPE 4 — Créer un compte Vercel

1. Va sur **https://vercel.com**
2. Clique sur **"Sign Up"**
3. Choisis **"Continue with GitHub"** ← IMPORTANT
4. Autorise Vercel à accéder à GitHub
5. ✅ Ton compte Vercel est lié à GitHub !

---

## ÉTAPE 5 — Déployer ton site

1. Sur le dashboard Vercel, clique sur **"Add New... > Project"**
2. Tu vas voir ton dépôt `probet` dans la liste
3. Clique sur **"Import"** à côté de `probet`
4. Laisse tous les paramètres par défaut
5. Clique sur **"Deploy"** (bouton noir)
6. Attends ~1 minute... 🎉

---

## ÉTAPE 6 — Accéder à ton site !

Vercel va te donner une URL du type :
```
https://probet-xyz123.vercel.app
```

**Copie cette URL** → C'est ton site, accessible de partout !

✅ **Ton site est en ligne !**
✅ **Les données se rafraîchissent automatiquement !**
✅ **Accessible depuis ton téléphone, PC, partout !**

---

## 🔄 METTRE À JOUR LES DONNÉES

Les données se mettent à jour **toutes les 5 minutes** automatiquement quand tu ouvres le site.

Tu peux aussi appuyer sur le bouton **"🔄 Actualiser"** en haut à droite.

---

## ❓ PROBLÈMES FRÉQUENTS

**Le site affiche "Erreur de chargement"**
→ Vérifie que les 3 fichiers sont bien uploadés sur GitHub
→ Va sur Vercel et regarde les "Logs" pour voir l'erreur exacte

**Je ne trouve pas mon URL**
→ Sur Vercel, va dans ton projet > "Deployments" > l'URL est en haut

**Je veux changer le nom de l'URL**
→ Sur Vercel > Settings > Domains > tu peux ajouter ton propre domaine

---

## 🚀 ALLER PLUS LOIN (Optionnel)

Si tu veux de vraies données 100% en temps réel :
- Inscris-toi sur **api-football.com** (plan gratuit disponible)
- Récupère ta clé API
- Dans le fichier `api/data.js`, remplace `key=demo` par ta vraie clé
- Push sur GitHub → Vercel redéploie automatiquement !

---

*Guide ProBet — Version 1.0*
*En cas de problème, fais une capture d'écran et demande de l'aide !*
