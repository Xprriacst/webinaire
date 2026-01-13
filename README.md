# Plateforme de Webinaire - Prospection Automatisée par l'IA

Plateforme complète pour héberger un webinaire sur la prospection automatisée, présenté par Polaris IA.

## 📁 Structure du projet

```
webinaire/
├── index.html           # Page d'inscription au webinaire
├── confirmation.html    # Page de confirmation avec lien WhatsApp
├── webinaire.html       # Page de diffusion du webinaire en direct
├── expire.html          # Page affichée après expiration du webinaire
├── styles.css           # Styles CSS globaux
└── README.md            # Ce fichier
```

## 🎯 Pages disponibles

### 1. Page d'inscription (index.html)
- Formulaire d'inscription complet
- Présentation des bénéfices du webinaire
- Liste des sujets abordés
- Redirection automatique vers la page de confirmation

### 2. Page de confirmation (confirmation.html)
- Message de confirmation de l'inscription
- Récapitulatif de ce qui va être envoyé par email
- **Section WhatsApp** avec proposition de rejoindre le groupe VIP
- Statistiques clés du système
- Lien vers la page du webinaire

### 3. Page de webinaire (webinaire.html)
- Badge "EN DIRECT" animé
- Lecteur vidéo intégré (YouTube/Vimeo)
- Contenu complet du script du webinaire :
  - Introduction et objectifs
  - Projection client
  - Pain points
  - Workflow du système
  - Étapes détaillées (génération, centralisation, CRM, emails)
  - Exercice A/B testing
  - Importance des relances
  - Présentation de l'offre Polaris IA
  - Pricing et offre spéciale
  - Calcul de ROI
  - Formulaire de contact
- Système de vérification d'expiration automatique

### 4. Page d'expiration (expire.html)
- Message indiquant que le webinaire est terminé
- Formulaire pour demander l'accès au replay
- Récapitulatif de ce qui a été manqué
- Formulaire de contact pour discuter du projet
- Stats et résultats clients
- FAQ rapide

## 🎨 Design et Style

Le design utilise :
- Une palette de couleurs professionnelle (bleu primaire, vert succès)
- Un dégradé violet en arrière-plan
- Des cartes blanches avec ombres pour le contenu
- Des animations subtiles (fadeIn, slideUp)
- Un design responsive (mobile-friendly)
- Des badges, alertes et icônes pour améliorer la lisibilité

## ⚙️ Configuration nécessaire

### 1. Modifier le lien WhatsApp

Dans `confirmation.html`, ligne 85 environ :
```html
<a href="https://chat.whatsapp.com/VOTRE_LIEN_DE_GROUPE" class="btn btn-primary">
```
Remplacez `VOTRE_LIEN_DE_GROUPE` par votre lien de groupe WhatsApp.

### 2. Intégrer la vidéo du webinaire

Dans `webinaire.html`, ligne 236 environ :
```html
<iframe src="https://www.youtube.com/embed/VOTRE_VIDEO_ID">
```
Remplacez `VOTRE_VIDEO_ID` par l'ID de votre vidéo YouTube, ou utilisez un lien Vimeo/autre plateforme.

### 3. Configurer la date d'expiration

Dans `webinaire.html`, ligne 619 environ :
```javascript
const webinarDate = new Date('2025-01-20'); // À adapter
```
Modifiez la date pour correspondre à la date de votre webinaire.

### 4. Intégrer le workflow MIRO

Dans `webinaire.html`, section "Vue globale du système", vous pouvez :
- Ajouter une image de votre diagramme MIRO
- Ou intégrer un iframe MIRO
- Ou laisser le texte descriptif actuel

## 📧 Intégration avec un backend

Actuellement, les formulaires stockent les données en `localStorage` et affichent des alertes. Pour une utilisation en production, vous devez :

1. **Connecter à une API backend** pour enregistrer les inscriptions
2. **Intégrer un service d'emailing** (SendGrid, Mailchimp, etc.)
3. **Connecter à un CRM** (HubSpot, Salesforce, etc.)
4. **Ajouter des analytics** (Google Analytics, Mixpanel, etc.)

### Exemple d'intégration avec un backend :

```javascript
// Dans index.html, remplacer la fonction submit par :
document.getElementById('registrationForm').addEventListener('submit', async function(e) {
    e.preventDefault();

    const formData = {
        nom: document.getElementById('nom').value,
        email: document.getElementById('email').value,
        telephone: document.getElementById('telephone').value,
        entreprise: document.getElementById('entreprise').value,
        poste: document.getElementById('poste').value
    };

    try {
        const response = await fetch('https://votre-api.com/register', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData)
        });

        if (response.ok) {
            localStorage.setItem('webinarRegistration', JSON.stringify(formData));
            window.location.href = 'confirmation.html';
        } else {
            alert('Une erreur est survenue. Veuillez réessayer.');
        }
    } catch (error) {
        console.error('Erreur:', error);
        alert('Une erreur est survenue. Veuillez réessayer.');
    }
});
```

## 🚀 Déploiement

### Option 1 : Hébergement statique (recommandé)

Déployez sur :
- **Netlify** (gratuit, facile) : https://www.netlify.com/
- **Vercel** (gratuit, performant) : https://vercel.com/
- **GitHub Pages** (gratuit, simple) : https://pages.github.com/

### Option 2 : Serveur web traditionnel

1. Uploadez tous les fichiers sur votre serveur
2. Assurez-vous que le serveur supporte les fichiers HTML statiques
3. Configurez votre domaine

## 📱 Responsive Design

Toutes les pages sont optimisées pour :
- Desktop (1200px+)
- Tablette (768px - 1199px)
- Mobile (< 768px)

## ✅ Checklist avant mise en ligne

- [ ] Modifier le lien WhatsApp dans `confirmation.html`
- [ ] Intégrer la vidéo du webinaire dans `webinaire.html`
- [ ] Configurer la date d'expiration dans `webinaire.html`
- [ ] Tester tous les formulaires
- [ ] Vérifier le responsive sur mobile
- [ ] Intégrer Google Analytics ou autre outil de tracking
- [ ] Configurer les emails transactionnels
- [ ] Tester le parcours complet utilisateur
- [ ] Ajouter les meta tags pour les réseaux sociaux (Open Graph)
- [ ] Optimiser les images si vous en ajoutez

## 🔧 Personnalisation avancée

### Changer les couleurs

Dans `styles.css`, modifier les variables CSS :
```css
:root {
    --primary-color: #2563eb;      /* Bleu principal */
    --primary-dark: #1e40af;       /* Bleu foncé */
    --secondary-color: #10b981;    /* Vert */
    /* ... */
}
```

### Ajouter Google Analytics

Avant la fermeture de `</head>`, ajouter :
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Ajouter un pixel Facebook

Avant la fermeture de `</head>`, ajouter :
```html
<!-- Facebook Pixel Code -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', 'YOUR_PIXEL_ID');
fbq('track', 'PageView');
</script>
```

## 📞 Support

Pour toute question ou assistance, contactez l'équipe Polaris IA.

## 📄 Licence

© 2025 Polaris IA - Tous droits réservés
