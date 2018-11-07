## Problèmes rencontrés
_Cette partie fut une des compliquées, dû au fait qu'un fichier Google Docs nous a été fourni et qu'on ne peut pas directement l'importer sur WordPress._

_Il a donc fallu passer par l'extension "Import" de WooCommerce et exporter le Google Docs en fichier csv._

_Néanmoins ce n'était pas suffisant, puisqu'il fallait ajouter des images et pouvoir gérer les différents attributs globaux des articles et WooCommerce a sa propre syntaxe pour le format csv._

_Pour connaître cette syntaxe j'ai crée un article moi-même depuis le back-office et l'ai exporté en csv. J'ai ensuite utilisé excel pour importer et modifié le fichier csv en me basant dessus pour les autres produits. Je l'ai ensuite exporté en csv. Sauf qu'excel écrit des virgules pour les tarifs avec les centimes, ce qui posait problème, il a donc fallut remplacer ces virgules par des points dans le fichier csv. (Utilisez un éditeur de texte qui permettra de le faire rapidement.)_

_Tout ceci a donné le fichier : projetweb_ecommerce-horlogerie/Dev/BaseDeDonnees/BD Horlogerie_import-wp.csv_

## Importation de la base
Allez dans la partie Produits du back-office

![](https://i.imgur.com/9jk6Tpm.png)

Cliquez sur Importer

![](https://i.imgur.com/NCKkKF1.png?1)

Choisissez le fichier csv et n'oublier pas de préciser que le séparateur CSV est un point virgule (;)

![](https://i.imgur.com/rqZkXzp.png)

Ne rien toucher à la partie "Mapper les champs CSV aux produits"

Exécutez l'import

Ne pas oublier d'ajouter la catégorie "En stock" aux produits pour qu'ils apparaissent dans cette catégorie

![](https://i.imgur.com/g0wFXqs.png)

![](https://i.imgur.com/T0u5wFw.png)