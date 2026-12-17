# TP 06

Binôme : Maël Compagnon et Arthur Marie

## J1

1. Hash du premier commit : `774c19c26f1077e541ef22c2f7bef18d74beba6d`

3. Secret dans `.env`, ajouté par le commit « fix » (e830e2c)

```
$ git filter-repo --path .env --invert-paths --force
$ git log --all --oneline -- .env
(rien)
```

Hash du premier commit après : `774c19c26f1077e541ef22c2f7bef18d74beba6d`, il n'a pas changé
« fix » a disparu, il ne contenait que `.env`
Les empreintes changent à partir de « fix 2 », parce que le parent change :

| Commit | Avant | Après |
|---|---|---|
| init | 774c19c | 774c19c |
| modifs | 54b88bc | 54b88bc |
| fix | e830e2c | supprimé |
| fix 2 | d55a500 | 4efd8f8 |
| final | 0990f86 | 56e98d6 |
| final VRAI | 153598f | 140fce0 |
| wip (test-marc) | b668f90 | 9d5efba |
| taux (nouvelle-tva) | 641a77f | 8364a34 |
| ça marche ??? (arrondi) | 2f9b51f | 7c74f6d |

## J3

Prédictions avant la fusion (étape 8)

Maël, 12:08 : conflit à la deuxième fusion, les deux branches modifient la même ligne de Panier.java
La version arrondi doit l'emporter : on garde 20 % arrondi au centime, rien dans le dépôt ne justifie 5,5 %

Arthur, 12:27 : conflit à la deuxième fusion. arrondi passe sans problème, puis nouvelle-tva bloque car elle modifie la même ligne de Panier.java.
C'est arrondi qui doit l'emporter : on garde 20 % arrondi au centime, rien n'indique qu'il faut passer à 5,5 %.

## Branche morte test-marc (issue 6)

Avant de la supprimer, on vérifie qu'elle ne porte rien qui manque à main :

```
$ git log --oneline main..origin/test-marc
9d5efba wip

$ git diff main...origin/test-marc
--- a/src/Stock.java
+++ b/src/Stock.java
@@ -14,3 +14,4 @@ public class Stock {
         return quantite;
     }
 }
+// essai
```

Un seul commit, « wip », qui ajoute un commentaire `// essai` à la fin de `Stock.java`. Rien à récupérer : la branche est supprimée sur GitHub une fois cette Pull Request fusionnée.
