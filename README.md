# Portfolio

Site portfolio personnel présentant mon profil de développeur full stack et une sélection de projets clients.

## Stack

- **React 18** + **TypeScript**
- **Vite** (build et serveur de dev avec HMR)
- **Tailwind CSS**, composants **Radix UI** et utilitaires `class-variance-authority` / `tailwind-merge`
- **Framer Motion** pour les animations, **Embla Carousel** pour les carrousels
- **React Router** pour la navigation entre les pages projets

## Fonctionnalités

- Pages dédiées aux projets clients avec routing
- Animations et carrousels en défilement automatique
- SEO : balises meta, Open Graph et Twitter Cards
- Design responsive, maquetté sur Figma

## Lancer le projet

```bash
yarn install
yarn dev    # serveur de développement
yarn build  # build de production dans dist/
```

## Déploiement

Le site est conteneurisé et déployé avec l'infrastructure du dépôt [docker-portfolio](https://github.com/SilverRayleigh9/docker-portfolio) : Docker, Nginx en production, Traefik pour le routage et le SSL, et un script de déploiement (préprod / prod via SSH et rsync).
