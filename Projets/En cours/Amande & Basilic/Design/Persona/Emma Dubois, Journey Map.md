---
cssclass: wide-page
---

-> [[Emma, la perfectionniste en transition vers le véganisme]]
-> [[Emma Dubois, User Story]]
# Besoin sélectionné :

Emma veut planifier rapidement son menu de la semaine avec des recettes véganes équilibrées et savoureuses, tout en découvrant de nouveaux plats pour ne pas tomber dans la routine.

# Journey Map

## Infos contextuelles

Persona : Emma Dubois, 29 ans
Objectif : Composer un menu de 6 repas pour la semaine
Timing : Dimanche 10h-11h30 (1h30 max)
Device : iPhone
Lieu : Chez elle, canapé, ambiance détendue


| Phase                | Actions Emma                          | Pensées                                    | Émotions                    | Pain Points                    | Opportunités                           | Test Architecture                           |
| -------------------- | ------------------------------------- | ------------------------------------------ | --------------------------- | ------------------------------ | -------------------------------------- | ------------------------------------------- |
| **RECHERCHE**        | Recherche Google "menu semaine vegan" | "J'espère trouver des idées rapides"       | Motivée, légèrement pressée | Trop de résultats généralistes | Premier contact via recette spécifique | ✅ Page recette = landing optimisée          |
| **PREMIÈRE RECETTE** | Consulte recette curry lentilles      | "Ça a l'air bon et rapide !"               | Enthousiasmée               | Info nutritionnelle pas claire | Photo appétissante + temps visible     | ✅ Design page recette efficace              |
| **DÉCOUVERTE**       | Scroll → "Recettes similaires"        | "Voyons ce qu'ils proposent d'autre"       | Curieuse                    | Suggestions pas assez variées  | Cross-navigation intelligente          | ⚠️ **À intégrer** : suggestions             |
| **EXPLORATION**      | Clic "Voir toutes les recettes"       | "Il faut que je trouve 5 autres plats"     | Déterminée                  | Trop d'options, où commencer ? | Filtres pré-paramétrés                 | ✅ Architecture "Toutes les recettes"        |
| **FILTRAGE**         | Filtre temps (<30min) + équilibré     | "Je veux du pratique mais sain"            | Efficace                    | Filtres pas assez intuitifs    | Raccourcis visuels                     | ⚠️ **À intégrer** : UX filtres mobile       |
| **ÉVALUATION**       | Évalue 8-10 recettes rapidement       | "Est-ce que ça va plaire à mon copain ?"   | Légèrement stressée         | Manque d'infos sur le goût     | Commentaires visibles                  | ✅ Système d'évaluation rapide               |
| **SAUVEGARDE**       | Ajoute 6 recettes aux favoris         | "Parfait, j'ai mon menu !"                 | Satisfaite                  | Pas de vue d'ensemble          | Collection "Menu semaine"              | ⚠️ **Besoin** : fonctionnalité organisation |
| **ORGANISATION**     | Voudrait générer liste courses        | "Maintenant il faut que je fasse ma liste" | Légère frustration          | Pas d'automatisation           | Génération auto liste                  | ❌ **Manque** : fonctionnalité avancée       |
| **PARTAGE**          | Envoie 2 recettes à son copain        | "Je vais lui montrer que c'est bon"        | Fière                       | Partage pas optimisé mobile    | Partage social fluide                  | ⚠️ **À optimiser** : UX partage             |
