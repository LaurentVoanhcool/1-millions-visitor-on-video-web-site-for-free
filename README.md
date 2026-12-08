

---

# 🎬 Laurent - Lecteur Vidéo Interactif

> Un lecteur vidéo YouTube transformé en une expérience interactive, avec navigation par chapitres, formulaires dynamiques et intégration Google Sheets, le tout sans backend.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![YouTube API](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://developers.google.com/youtube/iframe_api_reference)

---

## 📖 Table des matières

- [Concept](#-concept)
- [Fonctionnalités](#-fonctionnalités)
- [Architecture technique](#-architecture-technique)
- [Prérequis](#-prérequis)
- [Installation & Configuration](#-installation--configuration)
- [Utilisation](#-utilisation)
- [Structure du projet](#-structure-du-projet)
- [Détails du backend Google Apps Script](#-détails-du-backend-google-apps-script)
- [Conversation de conception](#-conversation-de-conception)
- [Feuille de route](#-feuille-de-route)
- [Contribution](#-contribution)
- [Licence](#-licence)

---

## 💡 Concept

Ce projet résout un problème simple : **comment créer une vidéo interactive, avec des formulaires et une navigation personnalisée, sans avoir à payer pour un hébergement backend ou à gérer un serveur ?**

L'astuce consiste à utiliser un lecteur YouTube standard, mais à le "déguiser" grâce à une rotation à 90° et à un masque de rognage. Cela permet de diffuser une vidéo au format portrait, tout en gardant le contrôle total sur l'interface utilisateur. Les formulaires, eux, envoient leurs données directement vers une Google Sheet via Google Apps Script, qui agit comme un backend gratuit et sans maintenance.

Le projet est conçu pour être hébergé sur n'importe quel service de pages statiques (comme **space.ship**, GitHub Pages, Netlify, etc.).

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
| :--- | :--- |
| **Rotation de la vidéo** | Le lecteur YouTube est pivoté de 90° pour s'afficher au format portrait. |
| **Masque de rognage** | Un cadre noir (`#crop-mask`) cache les éléments natifs de YouTube (titre, boutons, suggestions). Il disparaît après 4,5 s de lecture. |
| **Navigation par chapitres** | La vidéo est découpée en chapitres de 1 minute. Le menu central change automatiquement de titre et de bouton d'action à chaque nouvelle minute. |
| **Menu persistant** | Contrairement au masque, le menu de navigation et le bouton d'action restent toujours visibles à l'écran. |
| **Formulaires dynamiques** | Selon le chapitre, un formulaire spécifique s'ouvre (inscription, contact, devis, etc.). Les champs sont générés dynamiquement. |
| **Intégration Google Sheets** | Les données des formulaires sont envoyées à une Google Sheet via Google Apps Script, sans backend. |
| **Préchargement silencieux** | Une technique de "seek" silencieux précharge les segments suivants de la vidéo pour une lecture plus fluide. |
| **Configuration centralisée** | L'ID de la vidéo et l'URL du script Google sont définis dans des constantes en haut du fichier. |

---

## 🏗️ Architecture technique

Le projet repose sur une séparation stricte des couches, chacune ayant un rôle et un `z-index` distinct :

```
┌─────────────────────────────────────────┐
│  #modal-overlay (z-index: 50)          │  ← Formulaire / Texte
├─────────────────────────────────────────┤
│  #ui-layer (z-index: 10)               │  ← Menu de navigation (toujours visible)
├─────────────────────────────────────────┤
│  #crop-mask (z-index: 5)               │  ← Masque noir (disparaît après 4.5s)
├─────────────────────────────────────────┤
│  #player-wrapper (z-index: 1)          │  ← Lecteur YouTube (rotation 90°)
└─────────────────────────────────────────┘
```

- **`#player-wrapper`** : Contient l'iframe YouTube. Il est pivoté et mis à l'échelle pour masquer les bords.
- **`#crop-mask`** : Un cadre noir qui cache les contrôles de YouTube. Il disparaît en fondu après 4,5 secondes de lecture, mais réapparaît en cas de pause ou de changement de chapitre.
- **`#ui-layer`** : Le menu central avec le titre du chapitre, le bouton d'action et les flèches de navigation. Il est fixé en bas de l'écran avec un fond semi-transparent.
- **`#modal-overlay`** : La couche la plus élevée. Elle affiche le formulaire ou le contenu textuel lorsqu'une action est déclenchée.

---

## 📋 Prérequis

- Un navigateur web moderne (Chrome, Firefox, Safari, Edge).
- Un identifiant de vidéo YouTube (l'ID se trouve après `v=` dans l'URL).
- Un compte Google pour créer la Google Sheet et le script Apps Script.
- Un hébergement de pages statiques (space.ship, GitHub Pages, Netlify, Vercel, etc.).

---

## 🚀 Installation & Configuration

### Étape 1 : Cloner le dépôt

```bash
git clone https://github.com/votre-utilisateur/votre-repo.git
cd votre-repo
```

### Étape 2 : Configurer les constantes

Ouvrez le fichier `index.html` et modifiez les deux constantes en haut du fichier :

```javascript
// Configuration
const VIDEO_ID = 'hOgVAYpHPCc'; // <-- Remplacez par l'ID de votre vidéo YouTube
const GOOGLE_SHEET_URL = "COLLEZ_VOTRE_URL_APPS_SCRIPT_ICI"; // <-- URL du script Google
```

**Comment trouver l'ID d'une vidéo YouTube ?**
- Lien classique : `https://www.youtube.com/watch?v=`**`hOgVAYpHPCc`**
- Lien court : `https://youtu.be/`**`hOgVAYpHPCc`**
- Lien d'intégration : `https://www.youtube.com/embed/`**`hOgVAYpHPCc`**

### Étape 3 : Configurer le backend Google Sheets

1. Créez une nouvelle [Google Sheet](https://docs.google.com/spreadsheets/).
2. Dans la première ligne, ajoutez les en-têtes de colonnes suivants :
   `Date` | `Chapitre` | `Nom` | `Email` | `Password` | `Message`
3. Allez dans **Extensions > Apps Script**.
4. Remplacez le code par défaut par le script `doPost` (voir la section [Détails du backend](#-détails-du-backend-google-apps-script)).
5. Cliquez sur **Déployer > Nouveau déploiement**.
   - Type : **Application Web**
   - Exécuter en tant que : **Moi**
   - Qui a accès : **Tout le monde**
6. Copiez l'URL générée et collez-la dans la constante `GOOGLE_SHEET_URL`.

### Étape 4 : Héberger le fichier

Déposez le fichier `index.html` sur votre service d'hébergement statique. Aucune compilation n'est nécessaire.

---

## 🎮 Utilisation

1. Ouvrez la page dans votre navigateur.
2. Cliquez sur **"Entrer"** pour lancer la vidéo.
3. La vidéo démarre. Le masque noir disparaît après 4,5 secondes, mais le menu de navigation reste visible en bas.
4. Toutes les **1 minute**, le chapitre change automatiquement. Le titre et le bouton d'action du menu sont mis à jour.
5. Cliquez sur le **bouton d'action** pour ouvrir le formulaire ou le contenu correspondant au chapitre en cours.
6. Utilisez les **flèches `<` et `>`** pour naviguer manuellement entre les chapitres.
7. Remplissez et soumettez le formulaire : les données sont envoyées à votre Google Sheet.

---

## 📁 Structure du projet

```
.
├── index.html          # Page unique contenant le lecteur et toute la logique
├── README.md           # Ce fichier
└── assets/             # (Optionnel) Dossier pour les images ou ressources
```

Le projet est volontairement contenu dans un seul fichier HTML pour faciliter le déploiement et la portabilité.

---

## 🔧 Détails du backend Google Apps Script

Le script `doPost` reçoit les données JSON du formulaire, les analyse et les ajoute comme une nouvelle ligne dans la Google Sheet.

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);
    
    // Ajoute une ligne avec les données reçues.
    // Les champs non présents dans le formulaire restent vides.
    sheet.appendRow([
      data.date || "",
      data.chapitre || "",
      data.nom || "",
      data.email || "",
      data.password || "",
      data.message || ""
    ]);
    
    return ContentService.createTextOutput(JSON.stringify({"status": "success"}))
      .setMimeType(ContentService.MimeType.JSON);
      
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({"status": "error", "message": error.toString()}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

> [!NOTE]
> Le script utilise `mode: 'no-cors'` côté client. Cela signifie que le navigateur ne peut pas lire la réponse du serveur, mais la requête est bien envoyée. C'est une limitation de sécurité standard pour les appels cross-origin, et cela fonctionne parfaitement avec Google Apps Script.

---

## 💬 Conversation de conception

Ce projet est le fruit d'une conversation itérative avec l'assistant DeepSeek. Le lien vers l'échange complet peut être ajouté ici pour référence :

- [Conversation complète (lien à insérer)]
- https://chat.deepseek.com/share/3lydb465i2sfsa21ji

> **Note :** Le lien fourni n'a pas pu être chargé automatiquement lors de la rédaction de ce README. Si le lien est invalide ou expiré, vous pouvez le remplacer par un résumé des points clés de la discussion.

---

## 🗺️ Feuille de route

- [x] Rotation et masquage de la vidéo YouTube
- [x] Navigation par chapitres de 1 minute
- [x] Formulaires dynamiques par chapitre
- [x] Intégration Google Sheets via Apps Script
- [x] Menu persistant et indépendant du masque
- [ ] Système d'upload de fichiers vers Google Drive
- [ ] Thème sombre/clair pour l'interface
- [ ] Support de plusieurs vidéos (playlist)
- [ ] Tests automatisés de l'interface

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Voici comment procéder :

1. Forkez le dépôt.
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/nouvelle-fonctionnalite`).
3. Committez vos changements (`git commit -m 'Ajout d'une nouvelle fonctionnalité'`).
4. Poussez la branche (`git push origin feature/nouvelle-fonctionnalite`).
5. Ouvrez une Pull Request.

---

## 📄 Licence

Distribué sous la licence MIT. Voir le fichier `LICENSE` pour plus d'informations.

---

<p align="center">
  <i>Développé avec ❤️ pour des expériences vidéo interactives.</i>
</p>

---

### 💡 Notes pour vous

- **Lien de la conversation** : Le lien DeepSeek n'a pas pu être ouvert. J'ai donc ajouté une section dédiée où vous pourrez l'insérer manuellement. Si le lien est cassé, vous pouvez le remplacer par un résumé des échanges.
- **Personnalisation** : N'hésitez pas à adapter les badges, les sections et la feuille de route en fonction de l'évolution de votre projet.
