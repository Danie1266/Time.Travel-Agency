# TimeTravel Agency — Webapp Interactive

> Agence de voyage temporel fictive de luxe — projet pédagogique M1/M2 Digital \& IA

🌐 **URL déployée :** `https://v0-web-app-deployment-xi.vercel.app/`  
📁 **Repository :** `\[VOTRE\_REPO\_GITHUB\_ICI]`

\---

## 📖 Description

TimeTravel Agency est une webapp interactive mettant en scène une agence de voyage temporel haut de gamme. Elle propose une immersion dans trois époques iconiques à travers une interface moderne, des animations soignées et un agent conversationnel IA intégré.

\---

## 🛠️ Stack Technique

|Catégorie|Technologie|
|-|-|
|Frontend|HTML5, CSS3, JavaScript vanilla|
|Typographie|Google Fonts — Cinzel, Cormorant Garamond, Josefin Sans|
|Animations|CSS animations (keyframes, transitions)|
|IA Chatbot|Claude Sonnet via API Anthropic (`/v1/messages`)|
|Déploiement|Vercel (export statique HTML unique)|
|Hébergement assets|Inline SVG / CSS (aucune dépendance externe)|

\---

## ✨ Features Implémentées

### Interface \& Navigation

* **Hero animé** — étoiles scintillantes générées dynamiquement, anneaux rotatifs, effets de profondeur
* **Navigation fixe** avec scroll fluide entre sections
* **Design art déco sombre** — palette or/crème sur fond noir, typographies serif élégantes
* **Animations au scroll** — fade-in progressif via IntersectionObserver
* **Responsive** — adapté mobile et desktop

### Contenu

* **Section Agence** — présentation avec statistiques animées et horloge CSS
* **Galerie 3 destinations** — cartes interactives avec overlay, hover effects, illustrations SVG inline

  * Paris, Belle Époque 1889
  * Crétacé Supérieur, -65 millions d'années
  * Florence, Renaissance 1504
* **Modal de réservation** — formulaire complet avec sélection destination, dates, voyageurs
* **Footer** avec liens de navigation

### Intelligence Artificielle

* **Quiz de personnalisation** — 4 questions, recommandation de destination par algorithme de scoring
* **Agent Chronos (chatbot IA)** — widget flottant propulsé par Claude Sonnet (API Anthropic)

  * Personnalité définie : conseiller voyage temporel de luxe
  * Mémoire de conversation sur 8 messages
  * Suggestions rapides prédéfinies
  * Indicateur de frappe animé

\---

## 🤖 IA Utilisées

|Usage|Outil / Modèle|
|-|-|
|Génération du code|Claude Sonnet 4.6 (claude.ai)|
|Chatbot intégré|Claude Sonnet via API Anthropic|
|Visuels destinations|Illustrations SVG générées inline|

\---

## 📁 Structure du Projet

```
timetravel-agency/
├── index.html          # Application complète (single-file)
└── README.md           # Documentation technique
```

> Le projet est volontairement structuré en \*\*fichier unique\*\* pour faciliter le déploiement statique sur Vercel/Netlify sans configuration de build.

\---

## 🚀 Installation \& Déploiement

### Option A — Déploiement Vercel (utilisé pour ce projet)

1. Créer un repository GitHub avec `index.html` à la racine
2. Se connecter sur [vercel.com](https://vercel.com)
3. Importer le repository → déploiement automatique
4. URL publique générée instantanément

### Option B — Déploiement Netlify

1. Glisser-déposer `index.html` sur [app.netlify.com/drop](https://app.netlify.com/drop)

### Option C — En local

```bash
# Cloner le repo
git clone https://github.com/VOTRE\_USERNAME/timetravel-agency.git
cd timetravel-agency

# Ouvrir directement dans le navigateur
open index.html
# ou
npx serve .
```

\---

## 🔑 Configuration de l'API Anthropic

Le chatbot utilise l'API Anthropic directement depuis le client. Pour un usage en production, il est recommandé de passer par un backend pour protéger la clé API.

La clé est gérée automatiquement dans l'environnement Claude.ai lors du développement.

\---

## 🎨 Choix de Design

* **Esthétique** : Art déco sombre, inspiré du luxe horloger et des agences de voyage vintage
* **Couleurs** : Or `#C9A84C`, Crème `#F0E6D3`, Fond `#0A0806`
* **Typographies** : Cinzel (titres display), Cormorant Garamond (corps), Josefin Sans (UI)
* **Motion** : Animations CSS uniquement, pas de librairie externe — performances optimales

\---

## 📄 Licence

Projet pédagogique — M1/M2 Digital \& IA  
Usage éducatif uniquement. Les destinations de voyage sont entièrement fictives.

\---

*Créé avec Claude Sonnet 4.6 — TimeTravel Agency © 2025*

