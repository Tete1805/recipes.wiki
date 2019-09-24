Bienvenue sur le wiki de Recipes !

Je jette pêle-mèle des infos ici (plus pour moi que pour les autres pour l'instant).

Le site tourne sur express et nécessite donc Node.js (lien vers le site).
Une fois Node installé, npm install, puis npm start pour faire tourner le site en local.
Le site a besoin d'une base de données pour fonctionner, j'ai choisi MongoDB à l'époque pour tester.
Dans le dossier config, il y a une configuration de la base de données, il faut un user, un mot de passe et une url dans les variables d'environnement.
Dans la DB, il faudra donc créer un super user dans la db admin pour pouvoir créer un user adéquat dans la db recipes.
Pour lancer la db, il y a un script (mongod.bat).
Pour debug, npm run-script debug et vs code.
Le site a été créé sans formatter, ni linter, ni rien à l'époque et je remets tout ça doucement en place.
J'utilise maintenant ESLint comme linter et Prettier comme formatter.
Les views ont été créées avec Jade (devenu Pug ensuite).

Le site était un POC pour tester des technos à l'époque et je l'ai abandonné faute de temps et à cause de la concurrence.
Ceci dit, c'est un bon terrain de jeu pour de la refacto, du coup, je m'y remets. :)