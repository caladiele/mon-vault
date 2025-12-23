
## 🎨 Design Tokens

### Couleurs

#### Palette principale

```
Primary: #8B9A8C (vert sage)
Secondary: #F5F1EB (beige chaud)  
Accent: #D4A574 (ocre doux)
Text Primary: #2C2C2C
Text Secondary: #6B6B6B
Background: #FFFFFF
Surface: #FAFAFA
```

#### Dark Mode

```
Primary: #A4B5A5
Background: #1A1A1A
Surface: #2D2D2D
Text Primary: #E5E5E5
Text Secondary: #B0B0B0
```

#### États et feedback

```
Success: #4CAF50
Warning: #FF9800
Error: #F44336
Info: #2196F3
```

### Typographie

#### Familles

- **Headings** : [Votre serif actuel]
- **Body** : Inter/Source Sans Pro
- **Code** : Fira Code/Monaco

#### Échelle typographique

```
H1: 40px (2.5rem)
H2: 32px (2rem)
H3: 24px (1.5rem)
H4: 20px (1.25rem)
Body: 16px (1rem)
Small: 14px (0.875rem)
Caption: 12px (0.75rem)
```

#### Graisses

- **Regular** : 400
- **Medium** : 500
- **Semibold** : 600

### Espacements

**Système 8px** pour cohérence et alignement

```
XS: 4px     S: 8px      M: 16px
L: 24px     XL: 32px    XXL: 48px
XXXL: 64px  XXXXL: 96px
```

### Grilles

#### Desktop (1920px, 1440px, 1200px, 1024px)

- **Colonnes** : 12 colonnes
- **Gouttières** : 24px
- **Marges** : 32px

#### Mobile (768px, 320px)

- **Colonnes** : 4 colonnes
- **Gouttières** : 16px
- **Marges** : 16px

---

## ⚛️ Composants Atomiques

### 🔸 Atoms (Éléments de base)

#### Boutons

- **Primary** : Rempli, couleur primary
- **Secondary** : Outline, transparent
- **Ghost** : Texte seulement
- **Tailles** : Small (32px), Medium (40px), Large (48px)
- **États** : Default, Hover, Active, Disabled, Focus

#### Inputs & Contrôles

- **Text field** : Bordure subtle, focus bleu
- **Search field** : Avec icône loupe intégrée
- **Textarea** : Redimensionnable verticalement
- **Select dropdown** : Chevron custom
- **Checkbox** : Style custom aligné avec la marque
- **Radio button** : Cercles avec accent color
- **Toggle switch** : Pour dark mode, smooth animation

#### Texte & Typographie

- **Headings H1-H6** : Hiérarchie claire
- **Body text** : Regular, medium, small variants
- **Links** : Internal (subtil), External (avec icône), Notes (pointillés)
- **Quotes** : Style lettrine + guillemets typographiques
- **Code** : Background subtle, monospace

#### Icônes

**Navigation**

- Menu hamburger
- Search (loupe)
- User profile
- Dark/Light mode (soleil/lune)

**Saisonnalité**

- Winter (flocon)
- Spring (bourgeon)
- Summer (soleil)
- Autumn (feuille)

**Filtres & Actions**

- Clock (temps préparation)
- Fire (cru/cuit)
- Pile (nombre ingrédients)
- Gluten-free
- Wild plants
- Print, Download, Share
- Timer, Next, Previous

#### Images & Médias

**Ratios standardisés**

- Portrait : 2:3 (couvertures)
- Paysage : 4:3 (articles)
- Carré : 1:1 (profils)
- Grand angle : 16:9 (headers)

**États**

- Loading placeholder
- Error fallback
- Effet faded pour atmosphère vaporeuse

---

### 🔸 Molecules (Combinaisons simples)

#### Search Bar

- Input + bouton search + suggestions dropdown
- **États** : Empty, Typing, Results, No results
- Recherche live avec debouncing

#### Navigation Item

- Link + icône optionnelle + badge notifications
- **États** : Default, Hover, Active, Current page
- Breadcrumbs avec séparateurs

#### Recipe Meta

- **Time** : Icône clock + durée
- **Portions** : Icône + sélecteur réglette
- **Difficulty** : Étoiles ou points
- **Tags** : Saison, régime, origine
- Layout horizontal compact

#### Filter Chips

- Label + bouton remove (×)
- **États** : Selected, Hover, Disabled
- Multi-sélection avec compteur

#### Social Share

- **Platforms** : Pinterest, Facebook, Email, Copy link
- Bouton + icône + label
- Animation de confirmation

#### Newsletter Signup

- Input email + CTA button
- **États** : Empty, Valid, Invalid, Success
- Message de confirmation

#### Dark Mode Toggle

- Switch animé + icônes soleil/lune
- **États** : Light, Dark, Auto (système)
- Transition smooth

---

### 🔸 Organisms (Sections complexes)

#### Header Global

**Composition** : Logo + Navigation + Search + User menu + Dark toggle **Variants** :

- Logged out (CTA inscription)
- Logged in freemium (upgrade badge)
- Logged in premium (accès complet)
- Cook Mode (interface simplifiée)

#### Recipe Card

**Composition** : Image + Title + Meta + Tags + Actions (save, share) **Variants** :

- Grid view (homepage 3 colonnes)
- List view (résultats recherche)
- Featured (large avec excerpt)
- Skeleton loading

#### Article Card

**Composition** : Image + Category + Title + Excerpt + Read time + CTA **Variants** :

- Premium (badge + blur preview)
- Freemium (accès libre)
- Blog grid (magazine layout)
- Related articles (compact)

#### Filter Sidebar

**Composition** : Accordéons + Checkboxes + Apply/Reset **Sections** :

- Régimes alimentaires
- Saisons (icônes custom)
- Temps de préparation (slider)
- Difficulté (étoiles)
- Allergènes (badges)
- Ingrédients on/off

#### Recipe Header

**Composition** : Title + Hero image + Meta + Actions + Cook Mode toggle **Features** :

- Jump to recipe button
- Portion selector avec recalcul auto
- Print/Download/Share actions
- Cook Mode activation

#### Ingredients List

**Composition** : Portion selector + Liste + Checkboxes shopping **Features** :

- Recalcul automatique des quantités
- Substituts en FAQ déroulante
- Mode Cook (affichage simplifié)
- Noms ingrédients en sur-impression photo

#### Instructions Steps

**Composition** : Étapes numérotées + Photos process + Timers **Cook Mode** :

- Une étape à la fois
- Navigation Précédent/Suivant surdimensionnée
- Écran bloqué (pas de veille)
- Interface sombre optimisée

#### Premium Teaser

**Composition** : Preview contenu + Blur overlay + CTA upgrade **Contexts** :

- Article long format (lecture limitée)
- Ebook download (aperçu pages)
- Recipe exclusive (ingrédients cachés)

#### Footer

**Sections** :

- Navigation principale
- Contenus populaires
- Newsletter signup
- Réseaux sociaux
- Mentions légales

---

## 🏗️ Architecture & Organisation

### Structure Figma

```
🎨 Design System
├── 📋 Tokens (couleurs, typo, espacements)
├── ⚛️ Atoms  
├── 🧩 Molecules
└── 🏢 Organisms

📐 Wireframes
├── 📱 Mobile
└── 🖥️ Desktop

🎭 Maquettes HD
├── 🖥️ Desktop (8 pages)
└── 📱 Mobile (5 pages)

🔗 Prototypes
├── Navigation Flow
└── Cook Mode Flow
```

### Pages prioritaires

#### Desktop (8 maquettes)

1. **Homepage** - Hero + grilles recettes/articles
2. **Recipe Page** - Layout optimisé avec Cook Mode
3. **Article Long** - Format magazine avec teasers premium
4. **Recipe Listing** - Filtres + résultats grid
5. **Premium Dashboard** - Espace membre
6. **Pricing** - Comparaison offres
7. **Checkout** - Tunnel d'achat ebook/abonnement
8. **Article Premium** - Contenu intégral abonnés

#### Mobile (5 adaptations)

1. **Homepage Mobile** - Navigation prioritaire
2. **Recipe + Cook Mode** - Interface tactile optimisée
3. **Filters Mobile** - Overlay ou bottom sheet
4. **Article Mobile** - Lecture optimisée
5. **Dashboard Mobile** - Navigation simplifiée

---

## ⭐ Innovations UX Clés

### 1. Cook Mode

**Interface dédiée à la cuisine**

- Écran bloqué (pas de veille)
- Navigation surdimensionnée
- Une étape visible à la fois
- Interface sombre pour moins de fatigue
- Boutons tactiles larges

### 2. Filtres Avancés

**Recherche granulaire pour recettes**

- Multi-sélection intuitive
- Feedback temps réel (nombre résultats)
- Sauvegarde des filtres favoris
- Filtres par allergènes intelligents

### 3. Système Portions

**Recalcul automatique intelligent**

- Réglette interactive
- Conversion unités automatique
- Arrondi intelligent des quantités
- Sauvegarde préférences utilisateur

### 4. FAQ Recettes

**Substituts et adaptations**

- Déroulants contextuels
- Base de données substituts
- Adaptations par régime
- Conseils techniques intégrés

---

## 📅 Planning de Réalisation

### Semaine 1 : Fondations

**Objectifs** : Tokens + Atoms + début Molecules

- [ ] Finaliser palette couleurs (ratios contraste WCAG AA)
- [ ] Compléter bibliothèque typographique
- [ ] Créer grilles responsive
- [ ] Designer 15 Atoms essentiels

### Semaine 2 : Atomic Design

**Objectifs** : Molecules + début Organisms

- [ ] 12 Molecules fonctionnels
- [ ] Header/Footer/Navigation
- [ ] Cards (recipe + article)
- [ ] Système de filtres

### Semaine 3 : Haute Fidélité

**Objectifs** : Organisms + Templates

- [ ] 10 Organisms complets
- [ ] Cook Mode interface
- [ ] Premium teasers
- [ ] 8 templates desktop

### Semaine 4 : Premium & Features

**Objectifs** : Pages complexes + checkout

- [ ] Dashboard premium
- [ ] Pricing page
- [ ] Checkout flow
- [ ] États vides/erreurs

### Semaine 5 : Icônes & Animations

**Objectifs** : Assets + micro-interactions

- [ ] Bibliothèque icônes complète
- [ ] Transitions et hover effects
- [ ] Dark mode intégral
- [ ] Micro-animations

### Semaine 6 : Responsive & Finitions

**Objectifs** : Mobile + prototypes

- [ ] 5 pages mobile adaptées
- [ ] Prototypes interactifs
- [ ] Tests utilisateurs
- [ ] Handoff développement

---

## 🔗 Liens connexes

- [[Planning-Design]] - Roadmap détaillé 6 semaines
- [[Wireframes-Pages - Amande & Basilic]] - Structure et architecture pages
- [[UX-Features]] - Spécifications fonctionnelles détaillées
- [[Business-Plan]] - Contraintes business et objectifs
- [[Technical-Stack]] - Contraintes techniques pour le handoff

---

_Dernière mise à jour : Décembre 2024_ _Sources consolidées : amande&basilic - particules.md + amande&basilic - atomic design.md + Amande Basilic Structure Atomic Design.md_