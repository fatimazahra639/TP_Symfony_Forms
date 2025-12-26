# TP 3 - Les Formulaires en Symfony

## Informations
**Nom :** Fatima Zahra AMOUMI
**Date :** 26 Décembre 2025  
**Cours :** Développement Web - EHEI 2025/2026

## Description du projet
Ce projet implémente une page produit e-commerce avec un formulaire Symfony permettant d'ajouter des articles au panier. Le projet utilise Docker pour l'environnement de développement

### Composants implémentés

#### 1. Entity Product (`src/Entity/Product.php`)
Entité Doctrine représentant un produit avec les propriétés :
- `name` : Nom du produit
- `price` : Prix
- `description` : Description détaillée
- `brand` : Marque
- `color` : Couleur
- `connectivity` : Type de connectivité
- `batteryLife` : Autonomie de la batterie
- `imageUrl` : URL de l'image

#### 2. FormType CartItemType (`src/Form/CartItemType.php`)
Formulaire personnalisé Symfony avec :
- **Champ quantity** : 
  - Type : IntegerType
  - Validation : Min 1, Max 10
  - Style : Bootstrap form-control
  
- **Champ color** :
  - Type : ChoiceType
  - Options : Matte Black, Pearl White, Silver
  - Style : Bootstrap form-select
  
- **Bouton submit** :
  - Type : SubmitType
  - Style : Bootstrap btn-primary

#### 3. Controller ProductController (`src/Controller/ProductController.php`)
Gère la logique métier :
- Route `/product`
- Affichage des données du produit
- Création et traitement du formulaire
- Validation des données
- Messages flash de confirmation
- Redirection après soumission

#### 4. Templates Twig

**base.html.twig** :
- Structure HTML de base
- Intégration de Bootstrap 5.3
- Blocks pour le contenu et les scripts

**product/index.html.twig** :
- Layout responsive en 2 colonnes (Bootstrap Grid)
- Affichage de l'image produit
- Détails du produit (nom, prix, description, caractéristiques)
- Intégration du formulaire Symfony
- Affichage des messages flash

## Fonctionnalités implémentées

✅ Affichage d'un produit avec image et détails  
✅ Formulaire Symfony avec FormType personnalisé  
✅ Validation côté serveur (contraintes Symfony)  
✅ Sélection de quantité (1-10)  
✅ Choix de couleur via dropdown  
✅ Messages flash de confirmation  
✅ Design responsive avec Bootstrap 5  
✅ Architecture MVC respectée  
✅ Utilisation de Twig pour les templates  
✅ Configuration Docker complète  
✅ Separation of concerns (Entity, Form, Controller, View)

## Points techniques importants

### Personnalisation des formulaires Symfony
Le FormType `CartItemType` démontre :
- Utilisation des types de champs Symfony
- Personnalisation des attributs HTML
- Application de styles Bootstrap
- Ajout de contraintes de validation

### Intégration Bootstrap-Symfony
- Classes Bootstrap appliquées via `attr`
- Utilisation des helpers Twig pour les formulaires
- Messages flash avec alertes Bootstrap

## Conclusion

Ce TP m'a permis de :
- Comprendre le système de formulaires Symfony
- Maîtriser la création de FormTypes personnalisés
- Utiliser Docker pour un environnement de développement
- Intégrer Bootstrap avec Symfony
- Appliquer l'architecture MVC

## Auteur

Fatima Zahra AMOUMI  
EHEI - 2025/2026

