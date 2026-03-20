# Portfolio - site vitrine photographe

![Statut](https://img.shields.io/badge/Statut-En%20d%C3%A9veloppement-orange")
![Phase](https://img.shields.io/badge/Phase-MVP-blue")
![Optimisation](https://img.shields.io/badge/Optimisation-SEO%20%26%20Perf-3f8efb?logo=googlechrome&logoColor=white")
![Stack](https://img.shields.io/badge/Stack-React-61DAFB?logo=react&logoColor=black")
![Build](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white")
![Style](https://img.shields.io/badge/Style-Sass-CC6699?logo=sass&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-React%20Router-CA4245?logo=reactrouter&logoColor=white)

🌍 **Site en ligne :** [www.dnalepa.com](https://www.dnalepa.com/)

## Objectifs et besoins du projet

Ce projet correspond à la création d'un site vitrine sur-mesure pour une **photographe professionnelle**. L'objectif principal est de concevoir une **Single Page Application (SPA)** moderne, fluide et performante pour mettre en valeur ses travaux photographiques et ses galeries d'images. 

Les besoins fonctionnels et techniques qui ont motivé ce projet sont :

1. **Architecture & Maintenabilité** :
   - Utilisation de **React** pour structurer l'interface en composants réutilisables (`Header`, `Footer`, `Layout`, `OptimizedPicture`).
   - Utilisation de **Vite** pour une expérience de développement optimale, un temps de build réduit et un hot-reload instantané.

2. **Performance & Éco-conception (Core Web Vitals)** :
   - Création de composants sur-mesure pour le chargement paresseux (lazy loading) et l'optimisation des médias.
   - Suivi via des outils d'audits de performance continus.

3. **Optimisation du Référencement (SEO)** :
   - Injection dynamique de balises meta via un hook custom (`usePageMeta.js`).
   - Présence d'un `sitemap.xml` et d'un `robots.txt` pour une parfaite indexation par les moteurs de recherche.
   - Résolution des problématiques SEO communes aux SPA.

4. **Sécurité renforcée** :
   - Sécurisation du déploiement via des règles strictes définies dans le `.htaccess`.

## Stack technique

- **Frontend Core** : [React 19](https://react.dev/)
- **Routage** : [React Router v6](https://reactrouter.com/)
- **Bundler & Tooling** : [Vite](https://vitejs.dev/)
- **Stylisation** : [Sass (SCSS)](https://sass-lang.com/)

## Architecture du projet

```text
portfolio/
├── public/                 # Fichiers statiques, sitemap.xml, robots.txt, .htaccess
├── src/
│   ├── assets/             # Ressources et médias bruts (fonts, images)
│   ├── components/         # Composants UI partagés (Layout, Header, Navigation...)
│   ├── hooks/              # Hooks personnalisés (useCarousel, usePageMeta)
│   ├── pages/              # Vues complètes (Home, About, Projets portfolio...)
│   └── styles/             # Styles globaux (main.scss)
```