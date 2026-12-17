# Contribuer à inventaire-legacy

## Le principe

Rien n'arrive sur `main` sans Pull Request relue. `main` est protégée : un push direct est refusé.

Chaque changement suit le même trajet : une issue, une branche, une Pull Request qui ferme l'issue, une revue, une fusion.

## Les branches

Une branche par issue, créée depuis un `main` à jour :

```bash
git switch main
git pull
git switch -c <type>/<numéro>-<sujet-court>
```

| Type | Pour |
|---|---|
| `feat/` | une nouvelle fonctionnalité |
| `fix/` | une correction de bug |
| `docs/` | de la documentation seulement |
| `chore/` | le reste : nettoyage, configuration, version |

Exemples : `fix/4-arrondi-total`, `docs/7-changelog`.

Le sujet est en minuscules, mots séparés par des tirets, sans accent. Une branche fusionnée est supprimée.

## Les messages de commit

- Une première ligne de 72 caractères au plus, à l'impératif présent, qui dit ce que fait le commit : « Arrondit le total TTC au centime », pas « fix » ni « modifs ».
- Si le pourquoi n'est pas évident, une ligne vide puis une explication.
- Un commit = un seul changement. Relire `git diff --staged` avant chaque commit.
- Jamais de secret dans un commit. Les valeurs vont dans `.env`, qui est ignoré ; `.env.example` liste les variables sans valeur.

## Les Pull Requests

- Le titre reprend l'issue. La description contient `Closes #<numéro>` (en anglais, sinon l'issue ne se ferme pas), ce qui change et comment le vérifier.
- `javac src/*.java` doit compiler avant d'ouvrir la Pull Request.
- Une approbation de l'autre membre du binôme est obligatoire. On n'approuve jamais sa propre Pull Request.
- La revue cite un endroit précis du diff (fichier et ligne) : « Vérifié : … » ou une demande de modification argumentée.
- C'est l'auteur qui fusionne, une fois la Pull Request approuvée, avec un commit de fusion.
- En cas de conflit, la description explique ce que fait chaque version, ce qu'on garde et sur quelle information on s'appuie.

## Le suivi

Chaque issue a un label, un critère de fin et le milestone de la version visée. Elle avance sur le board : À faire, En cours, Fait.
