# Configuration n8n + Google Sheets pour les inscriptions webinaire

## 🎯 Objectif
Enregistrer automatiquement chaque inscription webinaire dans un Google Sheet.

## 📋 Prérequis
- Un compte n8n (Cloud ou self-hosted)
- Un compte Google
- Un Google Sheet créé pour stocker les inscriptions

---

## 🛠️ Étape 1 : Créer votre Google Sheet

1. Créez un nouveau Google Sheet
2. Nommez-le : **"Inscriptions Webinaire Polaris IA"**
3. Créez les colonnes suivantes dans la première ligne :
   - `Date inscription`
   - `Nom`
   - `Email`
   - `Téléphone`
   - `Entreprise`
   - `Poste`

---

## ⚙️ Étape 2 : Créer le workflow n8n

### 2.1 - Créer un nouveau workflow

1. Connectez-vous à n8n
2. Créez un nouveau workflow
3. Nommez-le : **"Webinaire - Inscription Google Sheets"**

### 2.2 - Ajouter un nœud Webhook

1. Ajoutez un nœud **"Webhook"**
2. Configurez-le :
   - **HTTP Method** : `POST`
   - **Path** : `webinaire-inscription` (ou ce que vous voulez)
   - **Response Mode** : `Respond Immediately`
   - **Response Code** : `200`
   - **Response Data** : `First Entry JSON`

3. **IMPORTANT** : Copiez l'URL de production du webhook (elle ressemble à ça) :
   ```
   https://votre-instance.app.n8n.cloud/webhook/webinaire-inscription
   ```

### 2.3 - Ajouter un nœud Google Sheets

1. Ajoutez un nœud **"Google Sheets"**
2. Connectez votre compte Google (suivez les instructions n8n)
3. Configurez le nœud :
   - **Operation** : `Append`
   - **Document** : Sélectionnez votre Google Sheet
   - **Sheet** : `Sheet1` (ou le nom de votre feuille)
   - **Columns** : Mappez les champs :

```
Date inscription    → {{ $json.date_inscription }}
Nom                 → {{ $json.nom }}
Email               → {{ $json.email }}
Téléphone           → {{ $json.telephone }}
Entreprise          → {{ $json.entreprise }}
Poste               → {{ $json.poste }}
```

### 2.4 - Connecter les nœuds

Webhook ➡️ Google Sheets

### 2.5 - Activer le workflow

Cliquez sur **"Active"** en haut à droite pour activer le workflow.

---

## 🔗 Étape 3 : Connecter le site web à n8n

1. Ouvrez le fichier `index.html`
2. Remplacez la ligne 112 :

```javascript
const N8N_WEBHOOK_URL = 'VOTRE_URL_WEBHOOK_N8N_ICI';
```

Par votre URL webhook :

```javascript
const N8N_WEBHOOK_URL = 'https://votre-instance.app.n8n.cloud/webhook/webinaire-inscription';
```

3. Sauvegardez le fichier

---

## ✅ Étape 4 : Tester

1. Ouvrez `index.html` dans votre navigateur
2. Remplissez le formulaire d'inscription
3. Cliquez sur "Réserver ma place"
4. Vérifiez que :
   - La redirection vers `confirmation.html` fonctionne
   - Une nouvelle ligne apparaît dans votre Google Sheet
   - Les données sont correctes

---

## 🚀 Améliorations possibles avec n8n

Une fois le système en place, vous pouvez facilement ajouter :

### 1. Envoi d'email automatique
Ajoutez un nœud **Email** ou **Gmail** après Google Sheets pour envoyer :
- Email de confirmation au participant
- Notification à l'équipe

### 2. Intégration CRM
Ajoutez un nœud pour envoyer les leads vers :
- HubSpot
- Salesforce
- Pipedrive
- Notion
- Airtable

### 3. WhatsApp automatique
Utilisez l'API WhatsApp Business pour envoyer un message de bienvenue

### 4. Zapier alternative
Créez des workflows complexes :
- Ajout automatique au calendrier
- Rappel 1h avant le webinaire
- Follow-up après le webinaire

---

## 🛡️ Sécurité

### Activer CORS (si nécessaire)

Si vous rencontrez des erreurs CORS, ajoutez un nœud **"Set"** entre Webhook et Google Sheets :

```
Headers:
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

### Protéger votre webhook

Ajoutez une authentification basique dans le nœud Webhook :
- **Authentication** : `Basic Auth`
- Définissez un username/password
- Mettez à jour le code JavaScript pour inclure les credentials

---

## 📊 Format des données reçues

Voici la structure JSON que n8n recevra :

```json
{
  "nom": "Jean Dupont",
  "email": "jean.dupont@entreprise.com",
  "telephone": "+33 6 12 34 56 78",
  "entreprise": "Mon Média",
  "poste": "direction",
  "date_inscription": "2025-01-13T14:30:00.000Z"
}
```

---

## 🐛 Debugging

### Le webhook ne fonctionne pas ?

1. Vérifiez que le workflow est **actif** dans n8n
2. Testez le webhook avec Postman ou curl :

```bash
curl -X POST https://votre-instance.app.n8n.cloud/webhook/webinaire-inscription \
  -H "Content-Type: application/json" \
  -d '{
    "nom": "Test",
    "email": "test@test.com",
    "telephone": "+33 6 12 34 56 78",
    "entreprise": "Test Corp",
    "poste": "direction",
    "date_inscription": "2025-01-13T14:30:00.000Z"
  }'
```

3. Consultez les logs dans n8n (onglet "Executions")

### Les données n'apparaissent pas dans Google Sheets ?

1. Vérifiez les permissions Google Sheets dans n8n
2. Vérifiez le mapping des colonnes
3. Assurez-vous que la première ligne du Sheet contient bien les en-têtes

---

## 📞 Support

Pour toute question sur n8n : https://community.n8n.io/
