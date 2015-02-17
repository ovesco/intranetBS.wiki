# Acquérir les sources
## Cloner le dépôt Git

## Installer composer

## Installer les dépendances à l'aide de composer
> composer update

# Mise en route
## Initialiser la base de données

## Peupler la base de donnée
> php app/console doctrine:schema:create

> php app/console doctrine:schema:update --force

# Données
## Générer des données de test
> php app/console app:populate create

> php app/console app:populate fill 500

## Indexer le contenu à rechercher
> php app/console fos:elastica:populate