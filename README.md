# Système d'Onboarding — Tom Menand

Système de présentation client ultra-simple. Un mot de passe = un site. Instantané.

## 🚀 Déploiement

### 1. Sur Vercel (Recommandé)

```bash
# Push sur GitHub
git init
git add .
git commit -m "Initial commit"
git push origin main

# Connecter à Vercel
# → Import project from GitHub
# → Framework: Other
# → Deploy
```

### 2. Sur Netlify

Glisser-déposer le dossier sur [netlify.com](https://netlify.com)

### 3. Sur GitHub Pages

Settings → Pages → Source: Deploy from branch → main / root

---

## ➕ Ajouter un nouveau client

### Étape 1 : Créer le dossier du site

```bash
mkdir sites/nom-client
cp -r dist-du-site/* sites/nom-client/
```

Le dossier doit contenir un `index.html` à la racine.

### Étape 2 : Ajouter le mot de passe

Dans `index.html`, trouvez la section `CLIENTS` et ajoutez :

```javascript
const CLIENTS = {
    'crecheT391': {
        name: 'Marie',
        business: 'Creche Tarnier',
        folder: 'sites/creche'
    },
    // AJOUTEZ ICI :
    'dupont2026': {
        name: 'Pierre',
        business: 'Atelier Dupont',
        folder: 'sites/dupont'
    }
};
```

### Étape 3 : Déployer

```bash
git add .
git commit -m "Add client: Atelier Dupont"
git push
```

Vercel déploie automatiquement.

---

## 🎨 Principes Cialdini intégrés

| Principe | Où |
|----------|-----|
| **Réciprocité** | "Votre espace a été préparé" — on a déjà travaillé pour eux |
| **Preuve sociale** | "Rejoint par 40+ professionnels" avec avatars |
| **Engagement** | 3 étapes claires, progression visible |
| **Autorité** | Branding Tom Menand, process structuré |
| **Rareté** | Timeline "J+2 maquette, J+5 en ligne" — délai court |

---

## 📁 Structure

```
onboarding-system/
├── index.html          # App principale (login, welcome, preview, rating, upload)
├── README.md           # Ce fichier
└── sites/
    └── creche/         # Site du client
        └── index.html
```

---

## 🔧 Personnalisation

### Couleurs

Dans `index.html`, modifiez les variables CSS :

```css
:root {
    --accent: #e85a3c;        /* Couleur principale */
    --accent-light: #fef3f1;  /* Couleur claire */
    --primary: #1a1a1a;       /* Texte/noir */
}
```

### Textes

Tous les textes sont en français et facilement modifiables dans le HTML.

---

## 📱 Responsive

- Mobile-first
- Breakpoints : 480px, 768px
- Preview adaptable : Desktop / Tablet / Mobile

---

## ⚡ Performance

- Zéro dépendance externe (sauf Google Fonts)
- Pas de build nécessaire
- Chargement instantané
