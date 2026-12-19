# 221 CONNECT — site de démonstration (prêt pour Vercel)

**Ce que c'est :** un site statique (HTML, CSS et JavaScript, un seul fichier `index.html`). Il n'y a rien à compiler.

**Ce que ce n'est pas :** une application avec base de données. Il n'y a ni serveur, ni comptes, ni base de données. Les annonces de test et les documents ajoutés restent **dans le navigateur de la personne qui les crée** et ne sont vus par personne d'autre. Le site l'annonce lui-même (bandeau « Version de démonstration »).

## Fonctions présentes
- Accueil, bibliothèque éducative (8 ressources fictives, recherche, filtres niveau/type, favoris), documents perdus et retrouvés (5 annonces fictives, filtres, formulaire, refus des données personnelles, rapprochement avec score).
- Ajout de documents (PDF, images, texte, Markdown, CSV, 10 Mo max) avec file de modération. En démonstration, le fichier reste sur l'appareil et la modération se fait sur ce même appareil.

## Variables d'environnement
**Aucune.**

## Déployer sur Vercel
1. Mettez ces trois fichiers (`index.html`, `vercel.json`, `LISEZ-MOI.md`) à la racine d'un dépôt GitHub **personnel**.
2. Sur vercel.com : *Add New… → Project* → importez le dépôt.
3. *Framework Preset* : **Other**. Laissez *Build Command*, *Output Directory* et *Install Command* **vides**. Cliquez *Deploy*.

Le forfait gratuit « Hobby » de Vercel est réservé à un usage personnel non commercial : vérifiez ses conditions avant une publication officielle.

## Étape suivante (vraie application)
Le dossier `application-next/` du paquet complet contient la base Next.js + Supabase de la vraie application (comptes, base de données, modération côté serveur). Elle n'est pas terminée : voir son `README.md`.
