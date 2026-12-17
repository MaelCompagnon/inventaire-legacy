# Audit du dépôt inventaire-legacy

État constaté à la reprise, avant toute modification.

## Défauts

| # | Défaut | Où | Pourquoi c'est un problème | Ce qu'on fait |
|---|---|---|---|---|
| 1 | Clé d'API commitée | `.env`, ajouté dans le commit « fix » | La clé de paiement est lisible par toute personne qui a accès au dépôt, et elle reste dans l'historique même si on supprime le fichier | Retirer `.env` de tout l'historique avec git filter-repo avant publication, ajouter `.env` au `.gitignore`, versionner un `.env.example` sans valeur |
| 2 | Fichiers compilés suivis | `target/Panier.class`, commit « fix 2 » | Un binaire se régénère à chaque compilation : il alourdit le dépôt et provoque des conflits inutiles | `git rm -r --cached target`, et `target/` + `*.class` dans le `.gitignore` |
| 3 | Copie de sauvegarde suivie | `src/Panier.java.bak`, commit « fix 2 » | Doublon de `Panier.java` qui ne sera plus à jour : on ne sait plus quelle version fait foi. Git garde déjà l'historique | Supprimer le fichier, ajouter `*.bak` au `.gitignore` |
| 4 | Messages de commit illisibles | « modifs », « fix », « fix 2 », « final », « final VRAI », « wip », « taux », « ça marche ??? » | Impossible de savoir ce que fait un commit sans ouvrir son diff | Format imposé dans CONTRIBUTING.md pour les commits suivants. On ne réécrit pas les anciens messages |
| 5 | Deux identités pour le même développeur | Marc Durand `marc.durand@perso.example` et m.durand `m.durand@ecole.example` | `git shortlog` compte deux personnes au lieu d'une, la traçabilité est faussée | Les regrouper avec un `.mailmap` (approfondissement) |
| 6 | Branche morte | `test-marc`, un seul commit « wip » qui ajoute `// essai` | Branche jamais fusionnée, sans contenu utile, qui encombre la liste | Vérifier avec `git log main..test-marc` qu'elle ne porte rien d'utile, puis la supprimer |
| 7 | Deux branches modifient la même ligne | `arrondi` et `nouvelle-tva`, ligne `return total * 1.20;` de `Panier.java` | Leur fusion produira un conflit. `nouvelle-tva` passe le taux de 20 % à 5,5 %, `arrondi` arrondit le total au centime | Les fusionner par Pull Request et justifier la résolution (J3) |
| 8 | Total non arrondi | `Panier.totalTtc()` | Le programme affiche `18.599999999999998` au lieu de `18.60` : un montant en euros doit être arrondi au centime | Traité par la branche `arrondi` |
| 9 | Pas de README | racine | On ne sait pas à quoi sert le projet ni comment le compiler | Ajouter un README.md |
| 10 | Pas de règles de contribution | racine | Chacun nomme ses branches et ses commits comme il veut, d'où les défauts 4 et 6 | Ajouter CONTRIBUTING.md |
| 11 | Pas de licence | racine | Sans licence, personne n'a le droit de réutiliser le code | Ajouter LICENSE (MIT) |
| 12 | Pas de .gitignore | racine | Rien n'empêche de recommiter `.env`, `target/` ou des `.bak` | Ajouter un .gitignore |
| 13 | Notes de travail versionnées | `notes.txt` (« à faire : README, tests, version 1.0 ») | Une liste de tâches dans un fichier se perd : sa place est dans des issues | Transformer son contenu en issues, puis supprimer le fichier |
| 14 | Aucune version publiée | tags et releases | On ne peut pas désigner une version livrée au client | Publier la v1.0.0 sur un tag annoté (J4) |
| 15 | Aucun test | `src/` | Rien ne vérifie que le calcul du panier ou le contrôle du stock fonctionnent | À noter pour une version suivante |

Le fichier `.depot`, ajouté au premier commit, contient l'identifiant propre à notre binôme : on le garde.

## Question pour le commanditaire

Quel taux de TVA s'applique aux produits du panier : 20 % (taux normal, actuel sur `main`) ou 5,5 % (taux réduit, branche `nouvelle-tva`) ? La réponse décide de la résolution du conflit au J3.

## Si le dépôt avait déjà été public

Retirer `.env` de l'historique ne suffit plus, car la clé a pu être copiée entre-temps :

1. Considérer la clé comme volée : la révoquer chez le fournisseur de paiement et en générer une nouvelle, avant tout le reste.
2. Vérifier dans les journaux du fournisseur que la clé n'a pas été utilisée.
3. Nettoyer l'historique, puis forcer la publication (`git push --force`) de toutes les branches et tags.
4. Demander à chaque personne qui a un clone de le supprimer et de recloner, sinon l'ancien historique peut revenir au prochain push.
5. Demander au support GitHub de purger les caches et les vues des anciens commits, et vérifier qu'aucun fork ne garde la clé.
