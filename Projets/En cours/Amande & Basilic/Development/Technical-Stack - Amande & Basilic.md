# Stack Technique - Amande & Basilic

_Configuration technique complète pour le développement du site_

---

## 🎯 Vue d'ensemble

**Objectif** : Développer un site performant, moderne et évolutif qui supporte le business model freemium/premium d'Amande & Basilic.

**Contraintes** :

- Performance élevée (< 0.5s)
- SEO optimisé
- Accessibilité WCAG AA
- Pas de Tailwind (CSS custom)
- Gestion premium/freemium
- Cook Mode fonctionnel

---

## 🛠️ Stack Technique Retenu

### Frontend

- **Framework** : Next.js 15 avec App Router
- **Language** : TypeScript (recommandé)
- **Styling** : CSS Modules (pas de Tailwind)
- **Animations** : Framer Motion
- **État** : Zustand + React Query

### Backend & Services

- **Base de données** : Supabase (PostgreSQL)
- **Authentification** : NextAuth.js v5
- **Paiements** : Stripe (abonnements + one-time)
- **CMS** : À définir (Sanity vs MDX local)
- **Email** : Service à sélectionner

### Infrastructure

- **Hébergement** : Vercel
- **CDN** : Vercel Edge Network
- **Monitoring** : Vercel Analytics + Sentry
- **Domain** : À configurer

---

## 📚 Plan de Formation Technique

### Prérequis validés ✅

- JavaScript ES6+ : Maîtrisé
- React bases : Acquis
- CSS/Flexbox/Grid : Maîtrisé

### Compétences à acquérir 🎯

#### Phase 0 : Remise à niveau (1 semaine)

**CSS moderne et responsive**

- [ ] CSS Grid avancé - [CSS Grid Garden](https://cssgridgarden.com/)
- [ ] Flexbox mastery - [Flexbox Froggy](https://flexboxfroggy.com/)
- [ ] Variables CSS et fonctions modernes
- [ ] **Exercice** : Reproduire la mise en page d'un site comme Medium ou Dev.to
#### Phase 1 : Next.js & TypeScript (1 semaine)

**Fondamentaux modernes**

- [ ] TypeScript Handbook - Types de base à avancés
- [ ] Next.js 15 Tutorial complet - App Router
- [ ] **Exercice** : Blog simple avec TypeScript + Next.js

#### Phase 2 : Gestion de contenu (1 semaine)

**MDX vs CMS Headless**

- [ ] MDX avec Next.js - Articles locaux
- [ ] Sanity CMS - Interface d'admin
- [ ] GROQ queries pour récupération contenu
- [ ] **Exercice** : Système d'articles avec métadonnées

#### Phase 3 : Authentification & BDD (1 semaine)

**User management**

- [ ] NextAuth.js v5 setup complet
- [ ] Supabase configuration et RLS
- [ ] Gestion rôles freemium/premium
- [ ] **Exercice** : Système de connexion fonctionnel

#### Phase 4 : Paiements (1 semaine)

**Monétisation**

- [ ] Stripe setup : produits et abonnements
- [ ] Webhooks pour sync database
- [ ] Customer portal et gestion billing
- [ ] **Exercice** : Checkout abonnement premium

#### Phase 5 : State & Performance (1 semaine)

**Optimisation**

- [ ] React Query pour data fetching
- [ ] Zustand pour état global
- [ ] Optimisation images et performances
- [ ] **Exercice** : Dashboard premium optimisé

#### Phase 6 : Styling & Animations (1 semaine)

**Interface utilisateur**

- [ ] CSS Modules architecture
- [ ] Framer Motion animations
- [ ] Dark mode implementation
- [ ] **Exercice** : Cook Mode avec animations

#### Phase 7 : Déploiement & Testing (1 semaine)

**Production ready**

- [ ] Vercel deployment et configuration
- [ ] Playwright testing end-to-end
- [ ] Performance monitoring
- [ ] **Exercice** : Site complet en production

#### Phase 8 : Projet final (1 semaine)

**MVP Amande & Basilic**

- [ ] Intégration complète des features
- [ ] Tests utilisateurs Cook Mode
- [ ] Optimisation finale
- [ ] **Livrable** : Site fonctionnel ready

**Durée totale** : 8 semaines de formation intensive

---

## 🎮 Fonctionnalités Clés à Développer

### 🍳 Cook Mode (Innovation #1)

**Spécifications techniques**

- Écran bloqué : `screen.wakeLock` API
- Navigation gestuelle : touch events
- Interface simplifiée : conditional rendering
- Timer intégré : Web Audio API pour notifications
- Persistance étape : localStorage fallback

**Challenges développement**

- Support cross-browser du wake lock
- Performance sur mobile/tablette
- Gestion des erreurs réseau

### 🔍 Filtres Avancés (Innovation #2)

**Architecture**

- URL state management pour SEO
- Debounced search avec React Query
- Multi-select avec state complexe
- Cache intelligent des résultats

**Base de données**

- Index optimisés pour filtres multiples
- Tags normalisés et relationnels
- Full-text search sur PostgreSQL

### 💳 Système Freemium/Premium

**Logic d'accès**

- Middleware Next.js pour protection routes
- Conditional rendering selon statut user
- Soft paywall avec preview content
- Analytics des conversions

**Stripe integration**

- Webhooks sécurisés avec signature
- Gestion des échecs de paiement
- Prorations et upgrades automatiques
- Customer portal embeddé

### 📱 Responsive & Performance

**Core Web Vitals**

- Image optimization avec `next/image`
- Code splitting par route
- Lazy loading des composants lourds
- Service Worker pour cache offline

**Accessibilité**

- Focus management
- Screen reader support
- High contrast mode
- Keyboard navigation complète

---

## 🏗️ Architecture Projet

### Structure de fichiers

```
/src
  /app                 # App Router Next.js 15
    /api              # API routes
    /(auth)           # Auth group routes  
    /(dashboard)      # Protected routes
    /globals.css      # Styles globaux
  /components
    /atoms           # Design system atoms
    /molecules       # Design system molecules  
    /organisms       # Design system organisms
  /lib
    /auth.ts         # NextAuth config
    /stripe.ts       # Stripe helpers
    /supabase.ts     # DB client
  /styles
    /modules         # CSS Modules
    /themes          # Dark/light themes
  /types             # TypeScript definitions
  /utils             # Helper functions
```

### Base de données (Supabase)

```sql
-- Tables principales
users              # Profils utilisateurs
subscriptions      # Statuts abonnements Stripe  
recipes            # Recettes avec métadonnées
articles           # Articles blog/premium
categories         # Catégorisation contenu
user_favorites     # Favoris utilisateurs
```

### API Routes critiques

```
/api/auth/*        # NextAuth handlers
/api/stripe/*      # Webhooks et checkout
/api/recipes/*     # CRUD recettes + filtres
/api/user/*        # Profil et préférences
```

---

## 🔧 Infrastructure & Services

### Comparatif Hébergement

|Service|Prix/mois|Avantages|Inconvénients|
|---|---|---|---|
|**Vercel**|0-20€|Next.js natif, Edge Network|Vendor lock-in|
|Netlify|0-19€|Bon DX, Functions|Moins optimal Next.js|
|Railway|5-20€|Full-stack, DB incluse|Moins mature|

**Recommandation** : Vercel pour l'écosystème Next.js

### Comparatif Email Services

|Service|Prix/mois|Limite emails|API|
|---|---|---|---|
|**ConvertKit**|25€|1000 contacts|Excellente|
|Mailchimp|10€|500 contacts|Bonne|
|Brevo|20€|Illimité|Correcte|

**Recommandation** : ConvertKit pour newsletter qualitative

### Services complémentaires

- **Analytics** : Vercel Analytics (privacy-first)
- **Error tracking** : Sentry free tier
- **Comments** : Solution custom ou Supabase
- **Search** : PostgreSQL full-text ou Algolia
- **CDN Images** : Vercel Image Optimization

---

## 🚀 Roadmap Développement

### Sprint 1-2 : Fondations (2 semaines)

- [ ] Setup Next.js + TypeScript + CSS Modules
- [ ] Design system en composants React
- [ ] Supabase schema et auth NextAuth
- [ ] Pages statiques principales

### Sprint 3-4 : Contenu & CMS (2 semaines)

- [ ] Système de recettes avec MDX ou Sanity
- [ ] Filtres avancés fonctionnels
- [ ] SEO et métadonnées automatiques
- [ ] Images optimisées et responsive

### Sprint 5-6 : Monetization (2 semaines)

- [ ] Stripe integration complète
- [ ] Système freemium/premium
- [ ] Dashboard utilisateur
- [ ] Newsletter signup et onboarding

### Sprint 7-8 : Innovations (2 semaines)

- [ ] Cook Mode avec wake lock
- [ ] Dark mode et préférences
- [ ] Animations Framer Motion
- [ ] Performance optimizations

### Sprint 9-10 : Production (2 semaines)

- [ ] Tests end-to-end Playwright
- [ ] Monitoring et analytics
- [ ] Migration contenu existant
- [ ] Launch et hot fixes

**Timeline totale** : 10 sprints = 20 semaines dev

---

## ⚠️ Risks & Mitigations

### Risques techniques

- **Performance mobile** → Tests continus sur devices
- **Compatibilité navigateurs** → Progressive enhancement
- **Complexité state** → Architecture simple avec Zustand
- **Stripe webhooks** → Retry logic et monitoring

### Risques projet

- **Over-engineering** → MVP first, features après
- **Formation trop longue** → Learning by doing
- **Budget hosting** → Monitoring coûts Vercel
- **SEO impact** → Transition progressive

---

## 🔗 Liens connexes

- [[Design-System]] - Spécifications design pour le développement
- [[Features-List - Amande & Basilic]] - Fonctionnalités détaillées à implémenter
- [[Business-Plan]] - Contraintes business et KPIs
- [[Infrastructure]] - Choix services et comparatifs coûts

---

_Dernière mise à jour : Décembre 2024_ _Source principale : Amande Basilic - Planning Formation Technique.md (restructuré)_