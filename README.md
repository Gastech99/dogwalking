# DogWalking - Application de Gestion de Promenades de Chiens 🐕

Cette application Rails permet de gérer les promenades de chiens en mettant en relation les propriétaires de chiens avec des dog-sitters professionnels.

## 🚀 Configuration requise

* Ruby version: 3.x
* Rails version: 7.x
* SQLite3
* Node.js
* Yarn

## 📦 Installation

1. Cloner le dépôt
```bash
git clone [url-du-repo]
cd dogwalking
```

2. Installer les dépendances
```bash
bundle install
yarn install
```

3. Configurer la base de données
```bash
rails db:create
rails db:migrate
rails db:seed
```

## 🗄️ Structure de la base de données

L'application utilise les modèles suivants :

* `Dog` - Informations sur les chiens
* `Dogsitter` - Informations sur les promeneurs de chiens
* `Stroll` - Gestion des promenades
* `City` - Localisation des promeneurs et des chiens

## 🛠️ Fonctionnalités

* Gestion des profils de chiens et de dog-sitters
* Planification des promenades
* Organisation par ville
* Interface utilisateur intuitive

## 🧪 Tests

Pour lancer la suite de tests :
```bash
rails test
```

## 🚀 Démarrer l'application

1. Lancer le serveur Rails :
```bash
bin/dev
```

2. Ouvrir votre navigateur à l'adresse : `http://localhost:3000`

## 📝 Contribution

1. Forker le projet
2. Créer votre branche (`git checkout -b feature/amazing-feature`)
3. Commiter vos changements (`git commit -m 'Add some amazing feature'`)
4. Pusher sur la branche (`git push origin feature/amazing-feature`)
5. Ouvrir une Pull Request


## ✨ Auteurs

* Membres du Groupe 8 de la 8ème cohorte chez ETP4AFRICA

## 🙏 Remerciements

* Équipe Rails pour le framework
* Contributeurs du projet
