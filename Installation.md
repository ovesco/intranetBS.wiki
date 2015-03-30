# Acquérir les sources
## Cloner le dépôt Git

## Installer composer

## Installer les dépendances à l'aide de composer
> composer update

# Mise en route
## Initialiser la base de données
> php app/console doctrine:schema:create

## Peupler la base de donnée
> php app/console doctrine:schema:update --force

# Données
## Générer des données de test
> php app/console app:populate create

> php app/console app:populate fill 500

## Générer les droits
> php app/console security:roles:build roles.yml

## Générer un user de login
Ajouter manuellement avec phpmyadmin dans security_users et roles_users

## Indexer le contenu à rechercher
> php app/console fos:elastica:populate