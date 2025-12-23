# Reading Lists thématiques - Hub Projet

## 📋 Définition du Projet

  
### Vision

Site proposant des parcours de lecture thématiques optimisés pour permettre aux utilisateurs d'acquérir des connaissances structurées sur un sujet donné.

  
### Concept Core

- **Produit** : Listes de livres organisées en "learning paths" avec progression pédagogique

- **Différenciation** : Curation éducative orientée objectif vs listes simples Goodreads/Amazon

- **Format** : "De zéro à expert en [X] : Le seul parcours de lecture dont vous avez besoin"


---

## 🎯 Positionnement Stratégique

### Différenciation vs Concurrence

#### Goodreads/Amazon

- **Eux** : "Livres sur Alexandre"

- **Nous** : "Comment devenir expert d'Alexandre en 15 livres dans l'ordre optimal"

#### Notre Valeur Ajoutée

- **Learning Path vs Liste simple** : Progression explicite Débutant → Intermédiaire → Expert

- **Ordre optimisé** avec justification ("Pourquoi Arrian avant Plutarque")

- **Alternatives par niveau** : Version express (5 livres) + version complète (15 livres)

- **Temps estimés** : "Ce parcours vous prendra 6-8 mois à raison de 2h/semaine"

- **Connexions entre sujets** : "Si Alexandre vous passionne, explorez aussi César"

### Approche Crédibilité

- **Positionnement** : Curateur/chercheur plutôt qu'expert autoproclamé

- **Méthodologie transparente** : "Cette liste a été compilée en analysant 47 discussions Reddit, 12 forums académiques, et les recommandations de 8 experts reconnus"

- **Sources exposées** : Liens vers sources principales + date de mise à jour

---

## 💰 Modèle Économique

  
### Monétisation Initiale

- **Primaire** : Affiliation Amazon (5% sur achats)

- **Secondaire** : Publicité ciblée

### Stratégie Pyramide

- **Tier 1 - Sujets porteurs** (5-10% des listes) : IA, Crypto, Entrepreneuriat 

- **Tier 2 - Niches rentables** (30% des listes) : Histoire militaire, Économie 

- **Tier 3 - Longue traîne** (60% des listes) : Alexandre, sujets spécifiques 

---

## 🔧 Fonctionnalités Validées

  
### MVP (Version 1.0)

- **Parcours adaptatifs** : 3 variantes par sujet (Express/Standard/Approfondi)

- **Connexions intelligentes** : Recommandations entre listes

- **Justifications détaillées** : Pourquoi chaque livre + ordre optimal

- **Progression visuelle** : Temps estimés + prérequis clairs

### Structure Type par Liste

- **12-15 livres** sélectionnés avec méthodologie rigoureuse

- **3 variantes adaptatives** : Express (5 livres) / Standard (10 livres) / Approfondi (15 livres)

- **Justification de l'ordre** + pourquoi chaque livre

- **Prérequis et objectifs** d'apprentissage clairs

- **Temps estimés** réalistes pour chaque phase

- **2-3 connexions** vers autres listes du site

### Quick Wins Identifiés

- **Progression visuelle** : Barre de progression interactive + badges

- **Calendrier personnalisé** : "Je lis 1h/semaine" → planning automatique

- **Format audio/vidéo** : Podcast 10min par livre

---

  

## 🔍 Processus de Recherche

  
### Méthodologie de Création (2h30 par liste)

#### Étape 1 - Sources Académiques (30min)

- Recherche syllabi universitaires : Harvard, Oxford, Yale, Princeton

- Mots-clés : "[Sujet] syllabus", "[Domaine] curriculum"

- **Récolte** : Livres + leur ordre dans cursus officiel


#### Étape 2 - Sources Communautaires (30min)

- **Reddit** : r/AskHistorians, r/history, subreddits spécialisés

- **Forums** : HistoryForum.com, discussions spécialisées

- **Goodreads** : Listes existantes pour identification gaps

- **Focus** : Livres mentionnés plusieurs fois + justifications

  
#### Étape 3 - Validation IA (60min)

- **Download** : 3-4 livres clés en PDF/ebook si disponibles

- **NotebookLM** : Upload → "Ce livre couvre-t-il bien [période] pour un [niveau] ?"

- **Perplexity** : "Quelle est la réputation académique de [auteur] ?"

- **Claude** : Analyse comparative et structuration
  
#### Étape 4 - Structuration Finale (30min)

- **Matrice de sélection** : Progression logique + Complémentarité + Accessibilité + Disponibilité Amazon

- **Création des 3 variants** adaptés aux différents niveaux

---


## 🛠 Architecture Technique

### Stack Retenu

- **Frontend** : Astro + React Islands (architecture hybride)

- **Database** : Supabase (PostgreSQL gratuit)

- **Hosting** : Vercel (edge functions incluses)

- **CMS** : Markdown + Frontmatter

- **Analytics** : Plausible + événements custom

### Solutions Techniques Spécifiques

- **Progress Tracking** : LocalStorage + Supabase sync optionnel

- **Personnalisation** : Astro SSR hybrid pour pages dynamiques

- **Affiliation Tracking** : Edge Functions pour liens Amazon personnalisés

- **Connexions intelligentes** : Algorithme côté build + JSON + hydratation client

### Avantages Architecture

- **Performance SEO** : Temps de chargement ultra-rapides

- **Coûts minimaux** : <10€/mois d'hébergement

- **Scalabilité** : 10 ou 1000 listes = même architecture

- **Fonctionnalités modernes** : Malgré base statique

---

## 📊 Stratégie de Validation

### 5 Questions Critiques à Résoudre

  

#### 1. Demande Réelle ✅ *En cours*

- **Test** : Volumes recherche + engagement Reddit sur format "learning path"

- **Outils gratuits** : Google Keyword Planner, Ubersuggest, AnswerThePublic

- **Sujet test** : [[Parcours de lecture - Empire Romain]] (consensuel, audience book-friendly)

#### 2. Viabilité Économique ⏳

- **Test** : 1 liste pilote, tracker revenus 3 mois

- **Seuil** : Minimum 30-50€/mois pour justifier investissement temps

#### 3. Faisabilité SEO ⏳

- **Test** : 3-4 mots-clés moyennement concurrentiels

- **Objectif** : Page 1-2 Google sur 1 mot-clé en 2-3 mois

#### 4. Efficacité Process ⏳

- **Test** : Chronométrer création 3 listes différentes

- **Objectif** : Process reproductible <10h par liste

#### 5. Différenciation Perçue ⏳

- **Test** : A/B test format classique vs "learning path"

- **Métriques** : Temps sur page + taux de clic

---

## 🚀 Planning & Milestones

### Contraintes

- **Temps disponible** : 1-2h/jour (hors lecture)

- **Budget** : Minimal (pas d'outils payants SEO)

- **Approche** : Lancement échelonné vs "big bang"


### Phase 1 - Validation Concept (Semaines 1-2)

- [ ] Test demande réelle : Empire Romain sur Reddit

- [ ] Analyse concurrentielle approfondie

- [ ] Validation processus de recherche sur 1 sujet

### Phase 2 - MVP Développement (Semaines 3-6)

- [ ] Setup architecture Astro + Supabase

- [ ] Création des 3 premières listes complètes

- [ ] Développement features core (variants, connexions)

- [ ] **MILESTONE : Lancement site + 3 listes**

### Phase 3 - Expansion Contrôlée (Semaines 7-12)

- [ ] +2 listes toutes les 3 semaines

- [ ] Optimisations SEO basées sur données réelles

- [ ] Tracking performance + ajustements

### Phase 4 - Scaling (Semaines 13-16)

- [ ] Finalisation des 10 listes MVP

- [ ] **MILESTONE : 10 listes complètes**

- [ ] Analyse performance + décision go/no-go expansion

### Objectif Timeline Global

- **6 semaines** : Site + 3 listes en ligne

- **3-4 mois** : 10 listes complètes

- **6 mois** : Validation économique + décision scaling

---

## 📈 Idées Futures (Post-MVP)

  
### Extensions Fonctionnelles

- **Reading companion premium** : Résumés + questions de réflexion (9,99€/mois)

- **Communauté de lecteurs** : Discord/Slack par parcours

- **Certification de parcours** : Quiz + certificat LinkedIn

### Optimisations Techniques

- **Formats multi-média** : Podcasts 10min par livre

- **Gamification avancée** : System de badges + progression sociale

- **IA personnalisée** : Recommandations basées sur historique

### Business Model Evolution

- **Revenus récurrents** : Abonnements premium

- **Partenariats** : Éditeurs + plateformes formation

- **Licensing** : Méthodologie vers entreprises/universités

---

## 🎯 Actions Immédiates

### Next Steps Définis

1. **Validation demande** : Test Empire Romain format A/B sur Reddit

2. **Choix 10 sujets** : Mix 50% expertise / 50% opportunités SEO

3. **Setup technique** : Architecture Astro + premières pages

4. **Métriques succès** : Définir seuils validation économique

### Décisions en Attente

- [ ] Sélection des 9 autres sujets pour MVP

- [ ] Définition métriques de succès précises

- [ ] Choix premiers sujets selon expertise personnelle

---

*Dernière mise à jour : 11 août 2025*  

*Status : Concept validé, en phase de validation demande*