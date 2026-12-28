# GreenDrive Emporium

GreenDrive Emporium est une application web de vente de voitures électriques. Elle propose un catalogue par marque, l'inscription et l'authentification des clients, la gestion des achats ainsi qu'une interface d'administration.

## Fonctionnalités

- Catalogue de voitures électriques classé par marque
- Inscription et connexion des clients
- Historique des achats pour chaque client
- Ajout, modification et masquage des véhicules depuis l'administration
- Tableau de bord administratif avec statistiques
- Envoi d'un e-mail de confirmation après un achat

## Technologies

- PHP
- MySQL avec PDO
- HTML, CSS et JavaScript
- Composer avec PHPMailer

## Prérequis

- PHP 8 ou supérieur
- Extension PDO MySQL
- MySQL ou MariaDB
- Composer
- Un serveur web compatible PHP (Apache, Nginx ou le serveur intégré de PHP)

## Installation

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/AYoubaadd/site-web-ventes_des-voitures-electriques.git
   cd site-web-ventes_des-voitures-electriques
   ```

2. Installer les dépendances PHP :

   ```bash
   cd Projet_web
   composer install
   ```

3. Créer une base MySQL nommée `projet_site_web`.

4. Créer les tables utilisées par l'application :

   - `clients` : informations des utilisateurs, identifiants et mots de passe hachés
   - `voitures` : description, prix, images, marque, catalogue et visibilité
   - `voitachat` : association entre un achat, une voiture et un client

   Le dépôt ne contient pas de fichier SQL de création de schéma. Les tables doivent donc être créées à partir des requêtes présentes dans les fichiers PHP.

5. Vérifier la connexion MySQL dans les fichiers PHP. La configuration actuelle utilise :

   ```php
   mysql:host=localhost;dbname=projet_site_web
   ```

   avec l'utilisateur `root` et un mot de passe vide. Adaptez ces valeurs à votre environnement.

## Lancement

Depuis la racine du dépôt, démarrer le serveur PHP intégré :

```bash
php -S localhost:8000 -t Projet_web
```

Puis ouvrir [http://localhost:8000/Acceuil.php](http://localhost:8000/Acceuil.php).

## Structure

```text
.
├── CNAME                  # Domaine personnalisé
├── README.md
└── Projet_web/
    ├── Acceuil.php        # Page d'accueil
    ├── affichvoit.php     # Catalogue
    ├── page_authentification.php
    ├── enregistr.php
    ├── gestion_achat.php
    ├── historique.php
    ├── admin.php         # Administration
    ├── emporium_en_chiffres.php
    ├── send_email.php    # Confirmation par e-mail
    ├── Style.css
    ├── composer.json
    └── images_acceuil/
```

## Configuration de l'e-mail

La fonctionnalité d'e-mail doit être configurée avant utilisation :

- remplacer les chemins locaux présents dans `send_email.php` par les fichiers de PHPMailer installés par Composer ;
- utiliser des variables d'environnement ou un fichier de configuration ignoré par Git pour les identifiants SMTP ;
- ne jamais enregistrer de mot de passe SMTP directement dans le dépôt.

## Sécurité

La configuration MySQL et les paramètres SMTP doivent être adaptés à votre environnement. Les mots de passe des utilisateurs sont hachés avec `password_hash`, mais les identifiants de services externes ne doivent jamais être versionnés.

## Auteur

Ayoub Addichane
