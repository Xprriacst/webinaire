# 🚀 Guide de Déploiement Rapide sur Netlify

## Méthode 1 : Drag & Drop (LA PLUS RAPIDE - 2 minutes)

### Étapes :

1. **Allez sur Netlify Drop** : https://app.netlify.com/drop

2. **Préparez vos fichiers** :
   - Téléchargez tous les fichiers du dossier `webinaire/` sur votre ordinateur
   - Vous devez avoir : `index.html`, `confirmation.html`, `webinaire.html`, `expire.html`, `styles.css`, `netlify.toml`

3. **Glissez-déposez** :
   - Faites glisser le dossier directement dans la zone Netlify Drop
   - Ou cliquez pour sélectionner les fichiers

4. **C'est tout !**
   - Votre site sera en ligne en quelques secondes
   - Netlify vous donnera une URL du type : `https://random-name-12345.netlify.app`

5. **Optionnel - Personnaliser le nom** :
   - Une fois déployé, allez dans "Site settings" > "Site details" > "Change site name"
   - Choisissez un nom comme `webinaire-polaris` ou `polaris-prospection`
   - Votre URL deviendra : `https://webinaire-polaris.netlify.app`

---

## Méthode 2 : Via GitHub (Automatique)

### Étapes :

1. **Connectez-vous à Netlify** : https://app.netlify.com

2. **Cliquez sur "Add new site" > "Import an existing project"**

3. **Choisissez GitHub** et autorisez l'accès

4. **Sélectionnez le repository** : `Xprriacst/webinaire`

5. **Sélectionnez la branche** : `claude/webinar-platform-0yINP`

6. **Configuration du build** :
   - Build command : laissez vide (ou `echo "Static site"`)
   - Publish directory : `.` (point)
   - Cliquez sur "Deploy"

7. **Netlify va automatiquement** :
   - Détecter le fichier `netlify.toml`
   - Déployer votre site
   - Vous donner une URL

### Avantages :
- Déploiements automatiques à chaque push
- Rollback facile
- Preview des branches

---

## Méthode 3 : Via Netlify CLI (Pour développeurs)

Si vous avez accès au terminal :

```bash
# 1. Installer Netlify CLI (déjà fait)
npm install -g netlify-cli

# 2. Se connecter à Netlify
netlify login

# 3. Déployer
cd /home/user/webinaire
netlify deploy --prod --dir .

# Ou créer un nouveau site et déployer en une commande
netlify deploy --prod --dir . --create-site
```

---

## Méthode 4 : Via Vercel (Alternative à Netlify)

### En ligne de commande :

```bash
# Installer Vercel CLI
npm install -g vercel

# Déployer (une seule commande)
cd /home/user/webinaire
vercel --prod
```

### Via l'interface web :

1. Allez sur https://vercel.com
2. Cliquez sur "Add New" > "Project"
3. Importez depuis GitHub
4. Sélectionnez votre repository
5. Déployez

---

## ⚠️ Avant le déploiement - Checklist

- [ ] Modifier le lien WhatsApp dans `confirmation.html` (ligne 85)
- [ ] Intégrer votre vidéo dans `webinaire.html` (ligne 236)
- [ ] Configurer la date d'expiration dans `webinaire.html` (ligne 619)
- [ ] Vérifier que tous les fichiers sont présents
- [ ] Tester en local si possible

---

## 🔗 Fichiers nécessaires pour le déploiement

Assurez-vous que ces fichiers sont présents :

```
✓ index.html (page d'inscription)
✓ confirmation.html (confirmation + WhatsApp)
✓ webinaire.html (page du webinaire)
✓ expire.html (page d'expiration)
✓ styles.css (styles globaux)
✓ netlify.toml (configuration Netlify)
```

---

## 📱 Domaine personnalisé (Optionnel)

Une fois déployé sur Netlify :

1. Allez dans "Domain settings"
2. Cliquez sur "Add custom domain"
3. Entrez votre domaine (ex: `webinaire.polaris-ia.com`)
4. Suivez les instructions pour configurer les DNS

---

## 🆘 Problèmes courants

### Le site ne s'affiche pas correctement
- Vérifiez que `styles.css` est bien dans le même dossier
- Vérifiez la console du navigateur (F12) pour les erreurs

### Les liens entre pages ne fonctionnent pas
- Assurez-vous que tous les fichiers HTML sont à la racine
- Les liens utilisent des chemins relatifs (`confirmation.html`, pas `/confirmation.html`)

### La vidéo ne s'affiche pas
- Remplacez `VOTRE_VIDEO_ID` par un vrai ID de vidéo YouTube
- Ou intégrez un lien Vimeo/autre plateforme

---

## ✅ Vérification post-déploiement

1. Testez toutes les pages :
   - [ ] Page d'inscription fonctionne
   - [ ] Redirection vers confirmation fonctionne
   - [ ] Lien WhatsApp fonctionne
   - [ ] Page webinaire s'affiche correctement
   - [ ] Page d'expiration est accessible

2. Testez sur mobile :
   - [ ] Responsive fonctionne
   - [ ] Formulaires sont utilisables
   - [ ] Boutons sont cliquables

3. Vérifiez les performances :
   - Utilisez Google PageSpeed Insights
   - Vérifiez les temps de chargement

---

## 🎉 Votre site sera accessible à :

- **Netlify** : `https://[votre-nom-de-site].netlify.app`
- **Vercel** : `https://[votre-nom-de-site].vercel.app`
- **Avec domaine personnalisé** : `https://webinaire.votre-domaine.com`

---

## 📞 Support

Si vous avez des questions ou des problèmes, consultez :
- Documentation Netlify : https://docs.netlify.com
- Documentation Vercel : https://vercel.com/docs
- Le fichier README.md pour plus d'informations
