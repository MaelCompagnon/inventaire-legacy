# inventaire-legacy

Petit projet Java, sans Maven, qui gère un panier et un stock :

- `Panier` additionne des prix hors taxes et calcule le total TTC ;
- `Stock` suit une quantité et refuse une sortie plus grande que le stock disponible.

## Lancer le projet

Il faut un JDK 17 ou plus récent (`javac -version`).

```bash
git clone https://github.com/MaelCompagnon/inventaire-legacy.git
cd inventaire-legacy
javac src/*.java
java -cp src Panier
```

Le programme affiche le total TTC d'un panier d'exemple (10,00 € et 5,50 € hors taxes).

Les paramètres du service de paiement se mettent dans un fichier `.env`, jamais versionné :

```bash
cp .env.example .env
```

Le code actuel ne lit pas encore ce fichier.

## Contribuer

Tout passe par une issue, une branche et une Pull Request relue. Les règles sont dans [CONTRIBUTING.md](CONTRIBUTING.md).

Les défauts relevés à la reprise du projet sont dans [AUDIT.md](AUDIT.md).

## Licence

[MIT](LICENSE)
