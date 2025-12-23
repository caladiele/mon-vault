[[Taxonomie -- Amande & Basilic | Taxonomie]]
# Architecture Globale

## Niveau 1: Navigation Principale


1. Recettes
	1. [[Recettes - Amande & Basilic | Toutes nos recettes]] 
	2. Recettes par catégories 
2. Une vie végane
	1. [[Végan, débuter sereinement -- Amande & Basilic | Végan, débuter sereinement]]
	2. La nutrition simplifiée
		1. Les essentiels
		2. Les mythes déconstruits
		3. Les pratiques alimentaires
	3. Vie pratique
	4. Questions fréquentes
3. Bien-être
	1. Beauté homemade
	2. Sérénité & équilibre
4. Homemade & créativité
	1. DIY
	2. Maison
5. Inspirations
	1. Escapades & Rencontres
	2. Découvertes
6. Perspectives
	1. Notre planète
	2. Notre société
	3. Bonnes nouvelles
7. Lettre d'information

### Navigation rapide (mobile)

1. Accueil
2. Recettes
3. Bien-être
4. Recherche
5. Menu

  
  
## Rôle

Agis ici en tant que développeur full stack, avec une double spécialité en dev Python et Next.js + MDX

Dans ce chat, tu vas m'aider à migrer une base de donnée d'articles issus de Wordpress vers la nouvelle architecture technique du site (Next.js + MDX).

## Etat des lieux actuels

J'ai déjà télécharger l'ensemble des articles au format JSON. 
Chacun des articles/recettes est rangé dans une arborescence qui représente sa catégorisation future. Quelques exemples pour bien comprendre:

- boissons-et-infusions\boissons-chaudes\chai-massala-bhoutan.json
	- boissons-et-infusions = catégorie principale
	- boissons-chaudes = sous-catégorie
	- chai-massala-bhoutan.json = post au format JSON
- entrees-et-aperitifs\blinis-crackers-et-biscuits-sales\crackers-aux-graines-fromage-frais.json
	- entrees-et-aperitifs = catégorie principale
	- blinis-crackers-et-biscuits-sales = sous-catégorie
	- crackers-aux-graines-fromage-frais.json = post au format JSON
- plats-principaux\boulettes-et-croquettes\boulettes-de-lentilles-corail.json
	- plats-principaux = catégorie principale
	- boulettes-et-croquettes = sous-catégorie
	- boulettes-de-lentilles-corail.json = post au format JSON
- bases-et-essentiels\faire-vinaigre-de-cidre-pommes.json
	- bases-et-essentiels = catégorie principale
	- faire-vinaigre-de-cidre-pommes = post au format JSON (ici pas de sous-catégorie)

Pour le moment, nous allons nous concentrer sur les recettes de cuisine uniquement, nous gèrerons les autres sections plus tard.

## Objectifs

L'objectif final est de parvenir à mapper les données issues de chacun des fichiers JSON en un équivalent MDX. 

Pour ça je te fournis plusieurs fichiers:
- un fichier d'exemple d'une recette au format JSON, afin que tu puisses voir comment les données sont structurées.
- un fichier d'exemple au format MDX, qui représente le nouveau format à utiliser
- un fichier csv qui va t'indiquer comment les données basiques doivent être mappées. La première colonne représente la donnée JSON, la seconde la donnée YAML équivalente.

## Gestion de la partie content.rendered

Concernant le mapping des metadonnées YAML suivantes, le script devra les extraires directement de la section "content.rendered" du fichier JSON.

### imageIntro

Le script doit chercher la première balise img contenu dans le contenu et appliquer le mapping suivant:
- src = imageIntro.src
- alt = imageIntro.alt
- caption n'existe pas côté JSON, c'est la donnée alt qui sera réutiliser ici
- credit restera toujours "Photo: Clémentine @amandebasilic"
- couleurDominante: '#FFFFFF' (je m'occuperai de cette partie plus tard)

### Section Recettes (marquée en commentaire du YAML)

- prepTime = valeur contenue dans la balise time avec l'attribut "prepTime"
- cookTime = valeur contenue dans la balise time avec l'attribut "cookTime"
- totalTime = valeur contenue dans la balise time avec l'attribut "totalTime"
- yield = valeur contenue dans la balise span avec l'attribut "recipeYield"

#### Ingredients et instructions

Pour le mapping des ingrédients, deux cas de figures:

1. Si la balise titre contenant "Ingredients" n'est pas suivi directement par une balise portant l'attribut "recipeIngredient" c'est que la recette comporte des sous-sections. Dans ce cas, le titre précédant les ingrédients sera mappé dans la métadonnée section (comme Salade dans le fichier exemple). Chaque contenu présent dans une balise marquée comme "recipeIngredient" sera ensuite mappé dans un des "items" des métadonnées YAML
   Important: Si une balise ne comportant pas l'attribut "recipeIngredient" apparaît entre deux ingrédients, c'est que c'est une nouvelle section d'ingrédients (comme Sauce dans le fichier exemple).  Dans ce cas, une nouvelle métadonnée section sera crée dans le YAML, elle prendra la valeur extraite dans la balise ne comportant pas l'attribut "recipeIngredient" et le mapping des ingrédients reprendra (dans une nouvelle liste d'items)
2. Si la balise titre contenant "Ingredients" est directement suivie d'une balise portant l'attribut "recipeIngredient", alors la metadonnée section restera vide ("") et l'ensemble des ingrédients seront mappées dans les items.

Le même principe s'applique pour les instructions. On recherchera la balise titre contenant "Instructions" et on appliquera le même mapping conditionnel des balises contenant "recipeInstructions" ou des puces li contenu dans la balise contenant "recipeInstructions" (mappée dans la liste de steps), en mappant les sections si nécessaires.

## Catégories 

Pour les données categoriePrincipale et sousCategorie, nous utiliserons le chemin dans lequel se situe le fichier.

Exemple: 
- boissons-et-infusions\boissons-chaudes\chai-massala-bhoutan.json
	- le fichier est dans le dossier boissons-et-infusions -> sa catégoriePrincipale est "Boissons & Infusions" (capitalise les premières lettres si elles sont suivi d'un "et" et transforme toujours "et" en "&")
	- il est dans le sous dossier boissons-chaudes -> sa sousCategorie est "Boissons chaudes" (ici par de "et", on ne capitalise donc que le premier mot)

## Contenu MDX

Le contenu MDX correspondra au contenu issu de content.rendered, expurgé de toute la partie incluse dans la balise contenant la classe recipeContainer

## Conclusion

Le reste des données YAML sera laissée vide pour le moment. Dans le cas où le script ne parviendrait pas à mapper certaines données, les metadonnées YAML posant problème seront laissées vide également et le problème sera reporté dans un fichier .md se présentant ainsi:

**nom_du_fichier**

- donnees_problematique_1
- donnees_problematique_2

**nom_du_fichier**

- donnees_problematique_1
- donnees_problematique_2


Analyse ces trois fichiers. Avant de créer le script qui permettra d'accomplir l'objectif, pose moi les questions qui nécessite une réponse si tu en as.

  
  

  
