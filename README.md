# 9ach

Boutique en ligne développée en PHP et MySQL. Le client peut parcourir le catalogue, rechercher un produit, gérer son panier et passer commande. L’espace d’administration permet de gérer les produits et de suivre les commandes.

## Parcourir le code

- `shop.php`, `product.php` et `search.php` affichent le catalogue et les résultats de recherche.
- `cart.php` et `checkout.php` gèrent le panier et la commande.
- `admin/` regroupe les écrans de gestion des produits et des commandes.
- `includes/9ach.sql` contient le schéma de la base et des produits de démonstration.

## Essai local

1. Activer PHP avec PDO MySQL et démarrer MySQL.
2. Ajuster la connexion locale dans `includes/db.php`, puis importer `includes/9ach.sql` dans une base vierge pour charger les produits de démonstration.
3. Depuis la racine du projet, lancer `php -S 127.0.0.1:8000`, puis ouvrir `http://127.0.0.1:8000`.
4. Pour essayer la gestion des commandes, créer son propre compte via le formulaire d’inscription, puis fixer `is_admin` à `1` pour ce compte dans la table `users` de sa base locale. Se connecter ensuite dans `admin/login.php`.
