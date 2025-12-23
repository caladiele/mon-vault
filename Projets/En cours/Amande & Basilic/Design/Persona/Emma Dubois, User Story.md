-> [[Emma, la perfectionniste en transition vers le véganisme]]
-> [[Emma Dubois, Journey Map]]

### User Story principale (Happy Path)


**En tant qu'** architecte d'intérieur de 29 ans en transition végane depuis 8 mois  
**Je veux** trouver rapidement des recettes véganes savoureuses et équilibrées  
**Afin de** planifier mes repas de la semaine en me faisant plaisir tout en gardant une alimentation saine et en pouvant rassurer mon entourage sur mes choix nutritionnels

## Parcours - Dimanche matin (Planification)

### Étape 1 : Déclenchement du besoin

```
Contexte : Dimanche 10h, sur son canapé avec un café
Déclencheur : "Il faut que je prépare mes repas pour la semaine"
État d'esprit : Motivée mais légèrement stressée par le temps
Device : iPhone en mode portrait
```

**User Story micro :**

> En tant qu'Emma, je veux accéder rapidement à une sélection de recettes de la semaine afin de ne pas perdre de temps à chercher.

### Étape 2 : Recherche et arrivée sur le site

```
Action : Recherche Google "menu semaine vegan équilibré"
Attente : Résultats avec photos appétissantes et temps de préparation visible
Premier contact : Page de la recette individuelle
```

**User Story micro :**

> En tant qu'Emma, je veux que la page de recette me donne envie d'explorer le reste du site afin de découvrir d'autres contenus utiles pour ma planification.

#### Parcours logique

**Étape a :** Consultation de la recette trouvée via Google 
**Étape b :** Découverte des suggestions "Recettes similaires" ou "Vous aimerez aussi" 
**Étape c :** Navigation vers "Toutes les recettes" ou "Catégories" pour compléter son menu

#### Enjeu UX

La page d'une recette doit:
- Donner envie d'explorer le site
- Proposer des liens vers d'autres recettes
- Faciliter la planification (sauvegarde, liste de courses)
- Montrer la richesse du contenu disponible
### Étape 3 : Navigation et filtrage

```
Contexte : Emma vient de consulter 1 recette via Google
Objectif : Trouver 4-5 autres recettes pour compléter sa semaine
État d'esprit : "Cette recette me plaît, voyons ce que le site propose d'autre"

Comportement probable :
1. Scroll en bas de la recette → "Recettes similaires" 
2. Clic sur 1-2 suggestions intéressantes
3. Navigation vers "Toutes les recettes" ou "Catégories" 
4. Filtrage par critères pratiques : temps, type de repas
5. Sauvegarde des recettes retenues
```

**User Story micro :**

> En tant qu'Emma qui a trouvé une première recette intéressante, je veux facilement découvrir d'autres recettes compatibles avec mon planning afin de composer mon menu de la semaine sans effort.

#### Enjeux UX

##### Enjeu 1 : Transition fluide depuis la page recette

**Défi :** Comment emmener Emma de "1 recette" vers "exploration du site" ?

**Solutions :**
- **Suggestions contextuelles** : "Recettes pour compléter ce repas"
- **Parcours guidés** : "Menu de la semaine avec cette recette"
- **CTA visibles** : "Voir toutes nos recettes < 30m"

##### Enjeu 2 : Filtrage intuitif sans friction

**Défi :** Emma veut de la variété mais sans passer 20 minutes à chercher

**Solutions :**

- **Filtres pré paramétrés** : "Equilibrée", "Menu express"
- **Suggestions intelligentes** : "Souvent associé à cette recette"
- **Raccourcis visuels** : Badges temps, difficulté, type de repas
##### Enjeu 3 : Efficacité mobile

**Défi :** 80% mobile, écran petit, attention limitée

**Solutions :**

- **Scroll infini** plutôt que pagination
- **Filtres** accessible en 1 clic
- **Sauvegarde rapide** en cœur/bookmark

### Étape 4 : Évaluation d'une recette

```
Contexte : Emma consulte une page de recette (depuis Google ou navigation) État d'esprit : "Cette recette me tente, mais est-ce que ça vaut le coup ?" Temps d'attention : 15-30 secondes max pour décider 
Éléments vérifiés en ordre de priorité : 
	1. Photo appétissante (impact visuel immédiat) ✓ 
	2. Temps <30min (critère éliminatoire) ✓ 
	3. Nombre d'ingrédients raisonnable ✓ 
	4. Commentaires/note globale (si présent) ✓ 
	5. Badge "équilibrée" (si présent) ✓ 
	6. Difficulté compatible avec son niveau ✓
```

**User Story micro :**

> En tant qu'Emma, je veux évaluer rapidement si une recette correspond à mes critères pratiques (temps, simplicité, saveur) afin de décider si ça vaut le coup de la tester cette semaine.


#### Parcours logique

**Étape a :** Première impression - Scan de l'image et des informations essentielles (temps, nombre d'ingrédients, nombre de commentaires)
**Étape b :** Validation rapide - lecture des ingrédients et scans des badges/tags associés
**Étape c :** Décision finale - lecture des commentaire et sauvegarde dans favoris

#### Enjeux UX

#####  Enjeu 1 : Évaluation en "scan" visuel

**Défi :** Emma doit pouvoir juger en 10 secondes si la recette lui convient

**Solutions :**

- **Hiérarchie visuelle claire** : Photo → Temps → Ingrédients -> Notes (si présente)
- **Badges visuels** : "Express", "Facile", "Testée 500+ fois"
- **Informations essentielles** au-dessus de la ligne de flottaison

##### Enjeu 2 : Lisibilité mobile

**Défi :** Afficher l'essentiel sans surcharge sur petit écran

**Solutions :**

- **Progressive disclosure** : Infos essentielles → "Voir plus"
- **Icônes universelles** : Horloge (temps), Étoiles (difficulté)
- **Scroll vertical fluide** plutôt qu'informations cachées

##### Enjeu 3 : Réduction de l'anxiété décisionnelle

**Défi :** Emma ne veut pas passer 5 minutes à analyser chaque recette

**Solutions :**

- **Validation rapide** : "Sélection Amande & Basilic", ""Recette populaire" (basé sur vues/commentaires)"
- **Réassurance** : "Parfait pour débutants", "Ingrédients du quotidien"


### Étape 5 : Sauvegarde et planification

```
Action : Sauvegarde 6 recettes dans "Mes favoris"
Besoin secondaire : Générer liste de courses automatique
Partage : Envoie 2-3 recettes à son copain par WhatsApp
```

**User Story micro :**

> En tant qu'Emma, je veux sauvegarder mes recettes sélectionnées et générer automatiquement ma liste de courses afin d'optimiser mon organisation hebdomadaire.

#### Enjeux UX

**Défi :** Emma doit pouvoir retrouver et organiser ses trouvailles

**Solutions :**

- **"Mes favoris"** visible en permanence
- **Collections** : "Menu semaine", "Lunch bureau"
- **Partage facile** vers son copain via un menu contextuel
---

## User Stories par fonctionnalité

### Recherche et filtrage

1. **En tant qu'** Emma **je veux** filtrer par temps de préparation **afin de** respecter mon planning chargé
2. **En tant qu'** Emma **je veux** voir si une recette est "équilibrée" **afin de** m'assurer qu'elle contribue à une alimentation variée
3. **En tant qu'** Emma **je veux** filtrer par "repas express" **afin de** simplifier mes repas de midi au bureau

### Contenu éducatif

4. **En tant qu'** Emma **je veux** des conseils nutritionnels simples **afin de** éviter les carences sans devenir experte
5. **En tant qu'** Emma **je veux** des guides de transition pratiques **afin de** savoir quoi faire concrètement au quotidien
6. **En tant qu'** Emma **je veux** des témoignages de personnes comme moi **afin de** voir que c'est possible sans être parfaite.
7. **En tant qu'** Emma **je veux** accéder à des articles scientifiques sur la nutrition végane **afin de** pouvoir argumenter face aux critiques de mon entourage

### Communauté et confiance

8. **En tant qu'** Emma **je veux** lire des commentaires d'autres utilisatrices **afin de** savoir si une recette vaut vraiment le coup
9. **En tant qu'** Emma **je veux** partager facilement une recette **afin de** montrer à mon copain que la cuisine végane peut être délicieuse
10. **En tant qu'** Emma **je veux** une communauté bienveillante **afin de** poser mes questions de débutante sans jugement

### Plaisir et praticité

10. **En tant qu'** Emma **je veux** sauvegarder mes recettes testées et approuvées **afin de** constituer mon répertoire personnel
11. **En tant qu'** Emma **je veux** des recettes qui ont l'air appétissantes **afin de** avoir envie de cuisiner après une longue journée
12. **En tant qu'** Emma **je veux** des alternatives simples aux plats que j'aimais **afin de** ne pas avoir l'impression de me priver

### Situations concrètes

13. **En tant qu'** Emma **je veux** sauvegarder mes recettes favorites **afin de** les retrouver facilement pour planifier mes semaines
14. **En tant qu'** Emma **je veux** des idées pour remplacer le fromage **afin de** retrouver les saveurs que j'aimais
15. **En tant qu'** Emma **je veux** des recettes "waouh" **afin de** impressionner mes invités et changer leur perception du véganisme
16. **En tant qu'** Emma **je veux** générer une liste de courses **afin de** faire mes achats efficacement
17. **En tant qu'** Emma **je veux** accéder au site rapidement sur mobile **afin de** chercher des idées pendant mes trajets


## User Stories des moments de doute

### Scenario "Crise de confiance"

**Contexte :** Mercredi soir, après remarque critique d'un collègue

16. **En tant qu'** Emma en questionnement **je veux** lire des articles positifs sur les bienfaits du véganisme **afin de** me sentir rassurée et fière de mes choix
17. **En tant qu'** Emma **je veux** lire des témoignages de réussite **afin de** me rassurer que je suis sur la bonne voie
18. **En tant qu'** Emma **je veux** des arguments simples et positifs **afin de** répondre aux critiques sans entrer en conflit
19. **En tant qu'** Emma **je veux** des recettes lunch "normales" **afin de** éviter les remarques au bureau

### Scenario "Urgence sociale"

**Contexte :** Invitation restaurant dernière minute

18. **En tant qu'** Emma **je veux** des phrases toutes faites **afin de** expliquer mes choix sans entrer dans un débat

### Scenario "Baisse de motivation"

**Contexte :** Mercredi soir, fatiguée, envie de commander des sushis

16. **En tant qu'** Emma démotivée **je veux** des recettes ultra-rapides et réconfortantes **afin de** ne pas craquer sur mes bonnes résolutions
17. **En tant qu'** Emma **je veux** me rappeler pourquoi j'ai choisi le véganisme **afin de** retrouver ma motivation

### Scenario "Week-end créatif"

**Contexte :** Dimanche matin, envie de cuisiner quelque chose de nouveau

20. **En tant qu'** Emma inspirée **je veux** découvrir de nouvelles saveurs **afin de** enrichir mon répertoire culinaire
21. **En tant qu'** Emma **je veux** des recettes qui mettent en valeur les légumes **afin de** créer de beaux plats comme dans ma déco d'intérieur

---
## Messages qui la touchent :

- "Des recettes qui marchent vraiment"
- "Vegan et gourmand, c'est possible"
- "Transition en douceur, à votre rythme"
- "Testées et approuvées par la communauté"
- "Sans prise de tête, avec plaisir"

## Critères d'acceptance globaux

### **Performance :**

- Temps de chargement mobile < 3 secondes
- Résultats de recherche affichés < 2 secondes
- Navigation intuitive en moins de 3 clics

### **Contenu :**

- Temps de préparation affiché sur chaque recette
- Niveau de difficulté clairement indiqué

### **UX/UI :**

- Interface mobile-first fluide
- Sauvegarde accessible en 1 clic
- Partage social intégré


