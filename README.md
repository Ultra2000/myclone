# MyClone

MyClone est une landing page moderne permettant de trouver votre sosie grâce à l’intelligence artificielle. L’interface est responsive, multilingue (FR/EN), et met l’accent sur la simplicité, la sécurité et la rapidité.

---

## Sommaire
- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Pré-requis](#pré-requis)
- [Démarrage rapide](#démarrage-rapide)
- [Structure du projet](#structure-du-projet)
- [Personnalisation](#personnalisation)
- [Internationalisation (i18n)](#internationalisation-i18n)
- [Accessibilité (a11y)](#accessibilité-a11y)
- [SEO](#seo)
- [Performance](#performance)
- [Déploiement](#déploiement)
- [Sécurité & Confidentialité](#sécurité--confidentialité)
- [FAQ](#faq)
- [Auteur](#auteur)
- [Licence](#licence)

---

## Aperçu
- Ouvrez `index.html` dans votre navigateur pour voir la landing page.
- La page charge TailwindCSS, Feather Icons et des polices Google via CDN.

## Fonctionnalités
- **Matching facial IA**: Trouvez des personnes qui vous ressemblent (démo UI).
- **Vie privée**: Données non envoyées côté serveur par défaut.
- **Rapidité**: Chargement instantané (HTML statique + CDN).
- **Multilingue**: Français et Anglais, avec sélecteur (FR/EN).
- **Design moderne**: TailwindCSS, Feather Icons, Google Fonts.
- **Formulaire d’inscription**: Validation frontend simple (email + photo).
- **Sections prêtes à l’emploi**: Hero, À propos, Fonctionnalités, Témoignages, FAQ, Footer.

## Pré-requis
- Aucun pré-requis obligatoire: un navigateur moderne suffit.
- Optionnel: serveur local pour tester en conditions proches d’une prod (recommandé).

## Démarrage rapide
- **Méthode 1 — Ouvrir directement**: double-cliquez sur `index.html`.
- **Méthode 2 — Python (HTTP local)**:
  ```bash
  cd /workspace
  python3 -m http.server 5173
  # Ouvrir http://localhost:5173
  ```
- **Méthode 3 — Node (serve)**:
  ```bash
  cd /workspace
  npx serve . -l 5173 --single
  # Ouvrir http://localhost:5173
  ```

## Structure du projet
```
/workspace
├── index.html     # Page unique avec HTML, styles Tailwind (via CDN) et JS inline
└── README.md      # Ce document
```

## Personnalisation
- **Contenus**: modifiez les textes, images et liens directement dans `index.html`.
- **Styles**: Tailwind est chargé via CDN. Ajustez les classes utilitaires dans le HTML.
- **Polices**: les polices sont chargées via Google Fonts et Adobe Fonts (Typekit). Remplacez/retirez les liens si besoin.
- **Icônes**: Feather Icons via CDN. Utilisez l’attribut `data-feather="icon-name"` puis `feather.replace()`.
- **Formulaire**: la validation est purement frontend. Pour envoyer des données, branchez un backend (ex: `fetch('/api/register', ...)`).

## Internationalisation (i18n)
La page supporte FR/EN via un objet `translations` et une fonction `setLang(lang)` qui met à jour les éléments par `id`.

- **Changer la langue par défaut**: la langue est autodétectée via `navigator.language`. Pour forcer une langue, appelez `setLang('fr')` ou `setLang('en')` au chargement.
- **Ajouter une langue**:
  1. Ajoutez le code de langue (ex: `es`) dans l’objet `translations` avec les clés existantes.
  2. Ajoutez un bouton de sélection (ex: `ES`) et reliez-le à `setLang('es')`.

Exemple minimal à ajouter dans `index.html` (JS):
```html
<script>
  translations.es = {
    'nav-home': 'Inicio',
    'nav-features': 'Funciones',
    // ... dupliquez et traduisez les autres clés comme dans fr/en
  };
  document.getElementById('lang-es').onclick = () => setLang('es');
</script>
```

## Accessibilité (a11y)
- Vérifiez les contrastes de couleur (classes Tailwind `text-`, `bg-` et `hover:`).
- Conservez des `alt` pertinents pour les images.
- Les boutons ont des états focus. Conservez/renforcez `focus:ring-*` si vous modifiez le style.
- Les liens du menu mobile se ferment automatiquement au clic (meilleure navigation clavier/mobile).

## SEO
- Mettez à jour le `<title>` et ajoutez une meta description:
  ```html
  <meta name="description" content="Trouvez votre sosie grâce à l’IA. Rapide, sécurisé, fun.">
  ```
- Vous pouvez ajouter des balises Open Graph/Twitter Card pour de meilleurs aperçus lors du partage.
- Ajoutez un favicon (ex: `/favicon.ico`).

## Performance
- **Images**: utilisez des images compressées et des tailles adaptées. Préférez `loading="lazy"` pour les images hors écran.
- **CDN**: idéal pour le prototypage. Pour la production, vous pouvez self-héberger les assets pour un contrôle total.
- **Fonts**: utilisez `preconnect`/`preload` si nécessaire pour accélérer le chargement des polices.

## Déploiement
- **GitHub Pages**: poussez sur la branche `main` et activez Pages (répertoire racine).
- **Netlify**: drag & drop du dossier ou connectez le repo (build inutile, site statique).
- **Vercel**: import du repo, framework « Other », output: racine.

## Sécurité & Confidentialité
- Par défaut, aucune donnée n’est envoyée à un serveur. Le formulaire est une démonstration UI.
- Pour une version connectée, ajoutez un backend sécurisé (HTTPS, validation, consentement explicite, suppression des données sur demande).

## FAQ
- **Comment mes données sont-elles protégées ?**
  - Par défaut, rien n’est transmis côté serveur. En production connectée, chiffrez en transit/au repos et documentez vos politiques.
- **Dois-je payer ?**
  - Non, la démo est gratuite.
- **Qui voit ma photo ?**
  - Dans cette version, personne: tout reste local au navigateur.

## Auteur
- BOURAIMA Fréjus

## Licence
Ce projet est open‑source, libre de réutilisation et de modification. Si vous avez besoin d’une licence formelle (ex: MIT), vous pouvez l’ajouter au dépôt. 
