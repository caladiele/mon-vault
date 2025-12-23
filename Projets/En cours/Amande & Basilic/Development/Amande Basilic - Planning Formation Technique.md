## Vue d'ensemble de la formation (6-8 semaines)

### Objectif

Acquérir toutes les compétences nécessaires pour développer Amande & Basilic avec le stack Next.js + React + TypeScript

### Prérequis validés

✅ **JavaScript** : Maîtrisé  
✅ **React bases** : Acquis  
✅ **CSS** : Maîtrisé (pas de Tailwind)

### Compétences à acquérir

🎯 **TypeScript** (optionnel mais recommandé)  
🎯 **Next.js 14 + App Router**  
🎯 **Authentification (NextAuth.js)**  
🎯 **Base de données (Supabase/PostgreSQL)**  
🎯 **Paiements (Stripe)**  
🎯 **Déploiement (Vercel)**

---
 
## Phase 0 : Remise à niveau et configuration

### Étape 0.1 : CSS Grid et Flexbox

**Tâches :**

1. **Réviser CSS Grid**
    - [x] Suivre le guide interactif [CSS Grid Garden](https://cssgridgarden.com/)  [completion:: 2025-07-01]
    - [ ] Lire la documentation [MDN CSS Grid](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_Grid_Layout)
    - [ ] Lire le guide [CSS Grid Layout Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
    - [ ] Visionner [CSS Grid Crash Course](https://www.youtube.com/watch?v=0xMQfnTU6oo)

    - [ ] **🛠️ Exercice pratique :** Créer 3 layouts différents : blog classique, magazine, et galerie
    - [ ] **🛠️ Exercice pratique :** Reproduire la mise en page d'un site comme Medium ou Dev.to

2. **Maîtriser Flexbox**
	- [ ] Compléter [Flexbox Froggy](https://flexboxfroggy.com/)
	- [ ] Étudier les cas d'usage Grid vs Flexbox sur [CSS-Tricks](https://css-tricks.com/quick-whats-the-difference-between-flexbox-and-grid/)

	- [ ] **🛠️ Exercice pratique :** Créer une navbar responsive et un système de cartes d'articles

### Étape 0.2 : CSS moderne et responsive design

**Tâches :**

1. **Variables CSS et fonctions modernes**
	- [ ] Lire les principaux articles de - [Modern CSS Solutions](https://moderncss.dev/)

2. **Responsive design avancé**
	- [ ] **🛠️ Exercice pratique :** Créer une page d'article responsive complète

### Étape 0.3 : React

**Tâches :**
- [ ] Suivre le guide interactif [React Foundation](https://nextjs.org/learn/react-foundations)

- [ ] **🛠️ Exercice pratique :** Créer un composant `ArticleCard` avec props
- [ ] **🛠️ Exercice pratique :** Créer un système de thème sombre/clair avec `useContext`


## Phase 1 : TypeScript & Next.js Fondamentaux

### TypeScript 

**Tâches :**
- [ ] Lire la documentation [TypeScript Handbook](https://www.typescriptlang.org/docs/) 

- [ ]  **🛠️ Exercice pratique :** Compléter les 13 challenges easy [Type Challenges](https://github.com/type-challenges/type-challenges)

### Next.js 15 Fondamentaux 

**Tâches :**
- [ ] Suivre le Tutorial interactif officiel [Next.js Learn Course](https://nextjs.org/learn)

- [ ] **🛠️ Exercice pratique :** Créer un layout de blog avec header/footer
- [ ] **🛠️ Exercice pratique :** Créer un mini- projet Next.js avec TypeScript

---

## Phase 2 : MDX et gestion de contenu

**Tâches :**

1. **Bases de MDX**
	- [ ] Lire la [documentation MDX](https://mdxjs.com/docs/getting-started/)
	- [ ] Lire la [documentation Next.JS MDX](https://nextjs.org/docs/pages/guides/mdx)

	- [ ] **🛠️ Exercice pratique :** Convertir 3 articles HTML en MDX
	- [ ] **🛠️ Exercice pratique :** Créer un composant `ImageWithCaption` réutilisable
	- [ ] **🛠️ Exercice pratique :** Créer un composant `Informations`

2. **Frontmatter et métadonnées**
	- [ ] Apprendre le fonctionnement de **Gray-matter**

	- [ ] **🛠️ Exercice pratique :** Créer 10 articles avec métadonnées complètes

---
## Phase 3 : Authentification & Base de Données

### NextAuth.js v5

**Focus :** Système d'authentification complet, providers, sessions

#### Concepts essentiels

- Configuration des providers (Google, Email)
- Callbacks et sessions
- Protection de routes
- Middleware pour l'authentification

#### Sources recommandées

**📚 Documentation :**

- [NextAuth.js Documentation](https://next-auth.js.org/) - Guide officiel
- [Auth.js Beta Docs](https://authjs.dev/) - Version 5 (plus récente)

**🎥 Vidéos :**

- [NextAuth.js Complete Guide](https://www.youtube.com/watch?v=1MTyCvS05V4) - CodeWithAntonio
- [Authentication in Next.js](https://www.youtube.com/watch?v=MD9eNmM2-jE) - Lee Robinson (Vercel)

**🛠️ Ressources pratiques :**

- [NextAuth.js Examples](https://github.com/nextauthjs/next-auth-example) - Exemples officiels

### Supabase & PostgreSQL (2-3 jours)

**Focus :** Database-as-a-Service, auth intégrée, API automatique

#### Concepts essentiels

- Setup Supabase project
- Schema design et migrations
- Row Level Security (RLS)
- Supabase Client dans Next.js
- Real-time subscriptions

#### Sources recommandées

**📚 Documentation :**

- [Supabase Documentation](https://supabase.com/docs) - Guide complet
- [Supabase + Next.js Guide](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs)

**🎥 Vidéos :**

- [Supabase Crash Course](https://www.youtube.com/watch?v=7uKQBl9uZ00) - Traversy Media (1h30)
- [Full Stack Next.js + Supabase](https://www.youtube.com/watch?v=0Fs96oZ4se0) - JavaScript Mastery

**🛠️ Ressources pratiques :**

- [Supabase Examples](https://github.com/supabase/supabase/tree/master/examples) - Projets d'exemple

### Exercices de fin de semaine

- [ ] Setup Supabase project avec tables de base
- [ ] Implémenter NextAuth avec Google + Email
- [ ] Créer un système de rôles (freemium/premium)
- [ ] Protéger des routes selon le statut utilisateur

---

## Semaine 3 : CMS Headless & Gestion de Contenu

### Sanity Studio (3-4 jours)

**Focus :** CMS headless, schemas, GROQ queries

#### Concepts essentiels

- Architecture headless CMS
- Schemas et validation
- Sanity Studio (interface d'administration)
- GROQ query language
- Images et assets management

#### Sources recommandées

**📚 Documentation :**

- [Sanity Documentation](https://www.sanity.io/docs) - Guide officiel
- [Sanity + Next.js Guide](https://www.sanity.io/docs/nextjs)

**🎥 Vidéos :**

- [Sanity CMS Crash Course](https://www.youtube.com/watch?v=32RP-sG1njE) - Traversy Media (1h)
- [Build a Blog with Sanity + Next.js](https://www.youtube.com/watch?v=OHH1YUQZ_K0) - Sanity

**🛠️ Ressources pratiques :**

- [Sanity Templates](https://www.sanity.io/templates) - Templates de démarrage
- [GROQ Cheat Sheet](https://www.sanity.io/docs/groq-cheat-sheet)

### GROQ & Content Fetching (1-2 jours)

**Focus :** Requêtes optimisées, performance, cache

#### Concepts essentiels

- Syntaxe GROQ de base à avancée
- Jointures et références
- Filtering et sorting
- Projections et performances
- Cache et revalidation

#### Sources recommandées

**📚 Documentation :**

- [GROQ Documentation](https://www.sanity.io/docs/groq) - Référence complète
- [GROQ Tutorial](https://www.sanity.io/docs/how-queries-work)

**🛠️ Outils pratiques :**

- [Vision Plugin](https://www.sanity.io/docs/the-vision-plugin) - Tester GROQ en temps réel
- [GROQ Playground](https://groq.dev/) - Environnement de test

### Exercices de fin de semaine

- [ ] Créer schemas pour recettes, articles, utilisateurs
- [ ] Setup Sanity Studio localement
- [ ] Maîtriser GROQ pour récupérer des données
- [ ] Intégrer Sanity avec Next.js (SSG)

---

## Semaine 4 : Paiements & E-commerce

### Stripe Integration (3-4 jours)

**Focus :** Paiements, abonnements, webhooks

#### Concepts essentiels

- Stripe Dashboard et configuration
- Checkout Sessions
- Subscription management
- Webhooks et événements
- Customer Portal

#### Sources recommandées

**📚 Documentation :**

- [Stripe Documentation](https://stripe.com/docs) - Guide officiel
- [Stripe + Next.js Guide](https://stripe.com/docs/development/nextjs)

**🎥 Vidéos :**

- [Stripe Payments Tutorial](https://www.youtube.com/watch?v=1r-F3FIONl8) - Web Dev Simplified (45min)
- [SaaS with Stripe Subscriptions](https://www.youtube.com/watch?v=fCXmFbBGiDU) - CodeWithAntonio (3h)

**🛠️ Ressources pratiques :**

- [Stripe Samples](https://github.com/stripe-samples) - Exemples officiels
- [Stripe CLI](https://stripe.com/docs/stripe-cli) - Tester webhooks localement

### Gestion des Abonnements (1-2 jours)

**Focus :** Lifecycle des abonnements, upgrades/downgrades

#### Concepts essentiels

- Customer lifecycle
- Proration et billing
- Trial periods
- Dunning management (échecs de paiement)

#### Sources recommandées

**📚 Guides :**

- [Subscription Lifecycle](https://stripe.com/docs/billing/subscriptions/overview) - Guide Stripe
- [SaaS Metrics](https://stripe.com/atlas/guides/saas-pricing) - Guide business

### Exercices de fin de semaine

- [ ] Setup Stripe en mode test
- [ ] Créer un checkout pour abonnements
- [ ] Implémenter webhooks pour sync database
- [ ] Gérer les statuts d'abonnement

---

## Semaine 5 : State Management & Performance

### React Query / TanStack Query (2-3 jours)

**Focus :** Cache intelligent, synchronisation serveur

#### Concepts essentiels

- Server state vs Client state
- Queries et mutations
- Cache management
- Background refetching
- Optimistic updates

#### Sources recommandées

**📚 Documentation :**

- [TanStack Query Docs](https://tanstack.com/query/latest) - Guide officiel
- [React Query Tutorial](https://react-query.tanstack.com/guides/queries)

**🎥 Vidéos :**

- [React Query Crash Course](https://www.youtube.com/watch?v=seU46c6Jz7E) - Codevolution (2h)
- [React Query in Practice](https://www.youtube.com/watch?v=DocXo3gqGdI) - ui.dev

### Zustand (State Management) (1-2 jours)

**Focus :** State global simple et performant

#### Concepts essentiels

- Store creation et usage
- Actions et selectors
- Persistence
- TypeScript integration

#### Sources recommandées

**📚 Documentation :**

- [Zustand Documentation](https://github.com/pmndrs/zustand) - README complet
- [Zustand Best Practices](https://docs.pmnd.rs/zustand/getting-started/introduction)

**🎥 Vidéos :**

- [Zustand State Management](https://www.youtube.com/watch?v=KCEjN-6LJao) - Coding Garden (30min)

### Performance Optimization (1-2 jours)

**Focus :** Core Web Vitals, optimisation Next.js

#### Concepts essentiels

- Image optimization
- Code splitting
- Bundle analysis
- Core Web Vitals
- Caching strategies

#### Sources recommandées

**📚 Guides :**

- [Next.js Performance](https://nextjs.org/docs/app/building-your-application/optimizing) - Guide officiel
- [Web.dev Performance](https://web.dev/performance/) - Google

**🛠️ Outils :**

- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - Audit performance
- [Bundle Analyzer](https://www.npmjs.com/package/@next/bundle-analyzer)

### Exercices de fin de semaine

- [ ] Implémenter React Query pour fetching data
- [ ] Setup Zustand pour state global
- [ ] Optimiser les images et performances
- [ ] Mesurer Core Web Vitals

---

## Semaine 6 : Styling & Animations

### CSS Modules & CSS-in-JS (2-3 jours)

**Focus :** Styling moderne sans Tailwind

#### Options recommandées

**CSS Modules (recommandé pour vous) :**

- Scoped CSS naturel
- Compatible avec votre approche CSS

**Styled-components (alternative) :**

- CSS-in-JS populaire
- Thème dynamique facile

#### Sources recommandées

**📚 Documentation :**

- [CSS Modules](https://github.com/css-modules/css-modules) - Guide officiel
- [Styled Components](https://styled-components.com/docs) - Documentation

**🎥 Vidéos :**

- [CSS Modules Tutorial](https://www.youtube.com/watch?v=DHjqpvDnNGE) - Web Dev Simplified
- [Styled Components Crash Course](https://www.youtube.com/watch?v=02zO0hZmwnw) - Traversy Media

### Framer Motion (2-3 jours)

**Focus :** Animations fluides et interactions

#### Concepts essentiels

- Basic animations
- Layout animations
- Gesture handling
- Page transitions
- Performance considerations

#### Sources recommandées

**📚 Documentation :**

- [Framer Motion Docs](https://www.framer.com/motion/) - Guide complet
- [Motion Examples](https://www.framer.com/motion/examples/) - Exemples interactifs

**🎥 Vidéos :**

- [Framer Motion Crash Course](https://www.youtube.com/watch?v=2V1WK-3HQNk) - Traversy Media (1h)
- [Advanced Framer Motion](https://www.youtube.com/watch?v=znbCa4Rr054) - Sam Selikoff

### Dark Mode Implementation (1 jour)

**Focus :** Thème sombre natif

#### Concepts essentiels

- CSS custom properties
- Theme context
- System preference detection
- Persistence across sessions

#### Sources recommandées

**📚 Guides :**

- [Dark Mode in Next.js](https://www.joshwcomeau.com/react/dark-mode/) - Josh Comeau
- [next-themes](https://github.com/pacocoursey/next-themes) - Library recommandée

### Exercices de fin de semaine

- [ ] Setup CSS Modules ou Styled Components
- [ ] Créer des animations avec Framer Motion
- [ ] Implémenter dark mode complet
- [ ] Créer votre design system en code

---

## Semaine 7 : Déploiement & DevOps

### Vercel Deployment (1-2 jours)

**Focus :** Déploiement continu, preview deployments

#### Concepts essentiels

- Git integration
- Environment variables
- Preview deployments
- Domain configuration
- Analytics et monitoring

#### Sources recommandées

**📚 Documentation :**

- [Vercel Documentation](https://vercel.com/docs) - Guide complet
- [Next.js Deployment](https://nextjs.org/docs/deployment) - Guide officiel

**🎥 Vidéos :**

- [Deploy Next.js to Vercel](https://www.youtube.com/watch?v=2HBIzEx6IZA) - Vercel (15min)

### Testing (2-3 jours)

**Focus :** Tests end-to-end pour features critiques

#### Concepts essentiels

- Testing philosophy
- Playwright setup
- User-centric testing
- CI/CD integration

#### Sources recommandées

**📚 Documentation :**

- [Playwright Documentation](https://playwright.dev/) - Guide officiel
- [Testing Library](https://testing-library.com/docs/react-testing-library/intro/) - Tests unitaires

**🎥 Vidéos :**

- [Playwright Crash Course](https://www.youtube.com/watch?v=Xz6lhEzgI5I) - Traversy Media (1h)

### Monitoring & Analytics (1-2 jours)

**Focus :** Suivi des performances et erreurs

#### Concepts essentiels

- Error tracking (Sentry)
- Performance monitoring
- User analytics
- Core Web Vitals tracking

#### Sources recommandées

**📚 Guides :**

- [Vercel Analytics](https://vercel.com/docs/analytics) - Analytics intégrées
- [Sentry Next.js](https://docs.sentry.io/platforms/javascript/guides/nextjs/) - Error tracking

### Exercices de fin de semaine

- [ ] Deploy sur Vercel avec CI/CD
- [ ] Setup testing avec Playwright
- [ ] Configurer monitoring et analytics
- [ ] Tests de performance en production

---

## Semaine 8 : Révision & Projet Pratique

### Révision des Concepts Clés (2 jours)

- [ ] Review architecture complète
- [ ] Identifier les points faibles
- [ ] Approfondir les concepts difficiles

### Mini-Projet Complet (3 jours)

**Objectif :** Reproduire les features essentielles d'Amande & Basilic

#### Features à implémenter

- [ ] Page d'accueil avec recettes
- [ ] Authentification complète
- [ ] Une recette avec Cook Mode basique
- [ ] Système d'abonnement simplifié
- [ ] Deploy en production

#### Critères de réussite

- [ ] Performance > 90 sur Lighthouse
- [ ] Fonctionnel sur mobile
- [ ] Types TypeScript corrects
- [ ] Tests e2e qui passent

---

## Ressources Complémentaires

### Newsletters & Blogs à suivre

- **[Bytes.dev](https://bytes.dev/)** - Newsletter JavaScript hebdomadaire
- **[React Newsletter](https://reactnewsletter.com/)** - Actualités React
- **[Next.js Blog](https://nextjs.org/blog)** - Actualités officielles

### Communautés & Discord

- **[Reactiflux](https://discord.gg/reactiflux)** - Communauté React/Next.js
- **[Next.js Discussions](https://github.com/vercel/next.js/discussions)** - Forum officiel
- **[r/reactjs](https://www.reddit.com/r/reactjs/)** - Communauté Reddit

### Outils de Développement

- **[React DevTools](https://react.dev/learn/react-developer-tools)** - Debug React
- **[Next.js DevTools](https://nextjs.org/docs/advanced-features/debugging)** - Debug Next.js
- **[TypeScript Playground](https://www.typescriptlang.org/play)** - Tester TypeScript
- **[Postman](https://www.postman.com/)** - Tester APIs

### Checklist de Validation par Semaine

#### Semaine 1 ✅

- [ ] Projet Next.js + TypeScript fonctionnel
- [ ] Routing dynamique maîtrisé
- [ ] Server/Client Components compris

#### Semaine 2 ✅

- [ ] Authentification complète
- [ ] Base de données Supabase opérationnelle
- [ ] Protection de routes implémentée

#### Semaine 3 ✅

- [ ] CMS Sanity configuré
- [ ] GROQ queries maîtrisées
- [ ] Content fetching optimisé

#### Semaine 4 ✅

- [ ] Stripe integration fonctionnelle
- [ ] Webhooks opérationnels
- [ ] Gestion abonnements complète

#### Semaine 5 ✅

- [ ] React Query implémenté
- [ ] Performance optimisée
- [ ] State management efficace

#### Semaine 6 ✅

- [ ] Styling system complet
- [ ] Animations fluides
- [ ] Dark mode fonctionnel

#### Semaine 7 ✅

- [ ] Deploy Vercel opérationnel
- [ ] Tests e2e en place
- [ ] Monitoring configuré

#### Semaine 8 ✅

- [ ] Mini-projet terminé
- [ ] Tous les concepts maîtrisés
- [ ] Prêt pour développement complet

Cette formation vous donnera toutes les compétences nécessaires pour développer Amande & Basilic avec confiance et efficacité !