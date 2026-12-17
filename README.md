# Saran-dalana 🇲🇬

Base de données ouverte des tarifs, itinéraires et coopératives de transport public à Madagascar, au format JSON.

![Licence : ODbL 1.0](https://img.shields.io/badge/licence-ODbL%201.0-blue)
![Format des données : JSON](https://img.shields.io/badge/donn%C3%A9es-JSON-lightgrey)
![Statut : en préparation](https://img.shields.io/badge/statut-en%20pr%C3%A9paration-orange)

> **Saran-dalana ambitionne de rendre les informations sur les transports à Madagascar accessibles, structurées et réutilisables par tous.**

> **État actuel du dépôt** : le projet démarre. Le dépôt ne contient pour l'instant aucun jeu de données. Tout ce qui est décrit comme « prévu » ou « envisagé » dans ce document n'existe pas encore.

## Sommaire

- [Présentation](#présentation)
- [Objectifs](#objectifs)
- [Jeux de données](#jeux-de-données)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Format et structure des données](#format-et-structure-des-données)
- [Fiabilité et vérification des données](#fiabilité-et-vérification-des-données)
- [Utilisation des données](#utilisation-des-données)
- [Contribution](#contribution)
- [Licence](#licence)
- [Feuille de route](#feuille-de-route)
- [Communauté](#communauté)

## Présentation

À Madagascar, les informations sur les transports publics (tarifs, lignes, coopératives) sont dispersées : elles circulent surtout par bouche-à-oreille, sur des réseaux sociaux ou dans des documents isolés. Elles sont difficiles à comparer, rarement datées et presque jamais exploitables par un programme.

Saran-dalana est un dépôt **Open Data** : il vise à rassembler ces informations dans des fichiers JSON structurés, publics. Une source de données commune et documentée.

## Objectifs

- Centraliser les informations sur les transports.
- Mettre à disposition des jeux de données publics.
- Améliorer la transparence des informations.
- Faciliter leur réutilisation par les développeurs.
- Encourager les contributions communautaires.

Principes du projet :

- Des données accessibles publiquement, au format JSON.
- Une organisation cohérente et documentée.
- La traçabilité et la fiabilité des informations.
- Aucune dépendance obligatoire à un serveur backend ou à une API.

## Jeux de données

| Jeu de données | Contenu | État |
| --- | --- | --- |
| Coopératives | Coopératives de transport | Prévu |
| Lieux | Villes et arrêts de départ et de destination | Prévu |
| Trajets | Liaisons orientées d'un lieu vers un autre | Prévu |
| Tarifs | Prix par coopérative, trajet et catégorie de véhicule | Prévu |




Le fichier [GLOSSARY.md](./GLOSSARY.md) définit les termes utilisés (coopérative, lieu, trajet, tarif, statut de vérification…).

## Format et structure des données

Aucun schéma n'est encore figé. L'exemple ci-dessous illustre la structure envisagée. **Toutes les valeurs sont fictives et ne représentent aucun tarif réel.**

```json
{
  "example": true,
  "cooperative": "Coopérative d'exemple",
  "route": {
    "from": "Lieu A",
    "to": "Lieu B"
  },
  "vehicle_category": "taxi-brousse",
  "price": null,
  "currency": "MGA",
  "effective_from": null,
  "source": null,
  "collected_at": null,
  "verified_at": null,
  "status": "unverified"
}
```

Conventions envisagées :

- Les clés JSON sont en **anglais** ; les valeurs textuelles (noms de lieux, de coopératives) sont en français usuel, avec le nom malgache dans un champ séparé si nécessaire.
- Un **trajet est orienté** : A → B et B → A sont deux trajets distincts.
- Un **tarif** correspond à une coopérative, un trajet et une catégorie de véhicule.
- Le prix est un **entier** exprimé en Ariary (`MGA`). Le champ `currency` permet d'ajouter d'autres devises plus tard.


## Fiabilité et vérification des données

Chaque enregistrement devra porter les informations suivantes :

| Champ | Rôle |
| --- | --- |
| `source` | Origine de l'information (obligatoire pour tout tarif) |
| `collected_at` | Date de collecte |
| `verified_at` | Date de la dernière vérification |
| `status` | Statut de vérification |

Statuts de vérification :

- `unverified` : information collectée mais pas encore confirmée.
- `verified` : information confirmée par au moins une source identifiable.
- `outdated` : information qui n'est plus d'actualité.

Les données `unverified` sont publiées à titre indicatif ; seules les données `verified` doivent être considérées comme fiables. Tout tarif sans source est refusé.

## Utilisation des données

Une fois les jeux de données publiés, les fichiers seront accessibles directement via l'URL « raw » de GitHub. Le dépôt est `https://github.com/eloi-charly01/saran-dalana` (la branche par défaut est supposée être `main`).

> Les chemins ci-dessous sont **à titre d'exemple** : ces fichiers n'existent pas encore.

**JavaScript**

```js
const url =
  "https://raw.githubusercontent.com/eloi-charly01/saran-dalana/main/data/cooperatives/exemple.json";

const response = await fetch(url);
const data = await response.json();
console.log(data);
```

**PHP**

```php
<?php
$url = 'https://raw.githubusercontent.com/eloi-charly01/saran-dalana/main/data/cooperatives/exemple.json';

$data = json_decode(file_get_contents($url), true);
var_dump($data);
```

## Contribution

Les contributions se font en français, par **Pull Request** sur GitHub. Vous pouvez :

- ajouter une coopérative ;
- proposer un nouveau tarif ;
- corriger une information ;
- améliorer la documentation.

Pour soumettre une Pull Request :

1. Créez un fork du dépôt, puis une branche dédiée.
2. Ajoutez ou modifiez les fichiers concernés.
3. Pour tout tarif, indiquez une **source** et la date de collecte ; les tarifs sans source sont refusés.
4. Ouvrez une Pull Request en décrivant clairement le changement.

Un guide de contribution détaillé n'existe pas encore.

## Licence

Le projet est placé sous licence **Open Database License (ODbL) 1.0** : les données peuvent être utilisées librement, à condition d'en citer la source et de partager sous la même licence les bases dérivées.


Texte de la licence : <https://opendatacommons.org/licenses/odbl/1-0/>

## Feuille de route

**Prévu**

- Création des premiers jeux de données (coopératives, lieux, trajets, tarifs).
- Ajout du fichier `LICENSE` et d'un guide de contribution.
- Définition de JSON Schema pour valider les fichiers.

**Évolutions possibles**

- Automatisation des contrôles de qualité (validation des JSON dans la CI).
- Prise en charge d'autres devises que l'Ariary.

## Communauté

Que vous soyez développeur, voyageur ou acteur du transport à Madagascar, votre aide est la bienvenue : signaler un tarif, proposer une coopérative, relire des données ou utiliser le jeu de données dans votre application. Ouvrez une *issue* ou une Pull Request sur [GitHub](https://github.com/eloi-charly01/saran-dalana).
