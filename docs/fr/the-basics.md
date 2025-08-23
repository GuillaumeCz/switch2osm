---
layout: page
title: Les Bases
lang: fr
---

# {{ title }}

## Le défi

Votre fournisseur de carte actuel vous offres deux choses:

* Une collection de `tiles` (tuiles, "morceaux" de carte sous forme d'image) assemblées ensemble pour construire la carte.
* Une API JavaScript, ou équivalent pour les applications mobiles, pour les visionner.

Afin de passer à l'utilisation d'OpenStreetMap, vous allez devoir les remplacer.

## Les tuiles

![Tuiles](/assets/img/tiles.webp){ align=left .off-glb }
Les tuiles de carte sont des images de (communément) 256 x 256 pixels qui sont construites ("rendues") à partir d'une base de données géographiques.

Si vous utilisez actuellement Google Maps, vous faites usage des tuiles de carte de Google, servies par google.com. Parce qu'OpenStreetMap est une association à but non-lucratif avec des resources limitées, il n'est pas possible de récupérere directement des tuiles de openstreetmap.org 
(voir les [conditions d'utilisations des tuiles](https://operations.osmfoundation.org/policies/tiles/){: target=blank}). A la place, vous pouvez :


* Générer vos propres tuiles, en téléchargeant la base de données libre de OSM et en les construisant vous-même.

* Ou faire appel à une fournisseur de service tiers (certains sont payant, d'autres libres, gratuits)

La base de données de la carte de OSM est appelée planet.osm. Elle est intégralement disponible, ainsi que les fichiers de mise à jour, sur [planet.openstreetmap.org](http://planet.openstreetmap.org/){: target=blank}.

Générer vos propres tuiles vous permet d'en contrôler l'apparence. Vous êtes en mesure de les personnaliser pour quelles apparaissent telles que vous le désirez. De façon alternative, il existe une multitude de services tiers possèdant une expertise en OSM qui fournissent des styles de carte utilisables.

### Tuiles raster ou vectorielles ?

Les tuiles raster et les tuiles vectorielles sont deux approches differentes pour la construction et l'affichage des données d'une carte. Chacuns ont leurs avantages et leurs inconvénients. Explorons les differences entre ces deux méthodes:

**Tuiles raster**

Les tuiles raster sont enssentiellement des images ou des photographies de carte. Celles-ci sont générées pour certains niveaux de zoom et sont stockés comme des fichiers images. Voici les caracteristiques clées des tuiles rasters:

* Les tuiles raster représentent des données cartographiques sous la forme d'une grille de pixels. Chaque tuile est une image statique qui décrit une portion de la carte à un niveau de zoom particulier.
* Les tuiles raster ont une apparance fixe, étant donné qu'elles sont générées avec un style prédefinit. Pour en modifier la représentation visuelle, il est necessaire de toutes les re-générer, ce qui peut être gourmand en ressources de calcul.
* Les fichiers de tuiles raster peuvent être plus lourds que ceux des tuiles vectorielles en raison du fait que ce sont des pixels qui sont stockés.
* Les tuiles raster sont adaptées pour l'affichage de styles cartographiques complexes, tels que des cartes topographiques ou de l'imagerie satellite, rayant un fin niveau de détails.
* Les tuiles raster offrent relativement peu de possibilité d'intéractions en dehors du zoom. Les intéractions avec les cartes, comme en modifier l'apparence dynamiquement sont des processus complexes.

**Tuiles vectorielles**

Les tuiles vectorielles représentent les données de la carte sous forme d'une collection d'élements géométriques, tels que des points, lignes et polygones. Voici les caractéristiques des tuiles vectorielles:

* Les tuiles vectorielles stockent des formes géométriques et leurs attributs de façon individuelle. Ces formes peuvent être changées d'échelle, pivotées et modifiées en temps réel, ce qui permet une large flexibilité en plus d'importantes possibilitées de personnalisation.
* Les tuiles vectorielles permettent de modifier dynamiquement l'apparance et les fonctionnalités d'une carte. Le style de chaque forme (couleur, épaisseur des traits, positionnement des étiquettes, ...) peuvent être instantanément édité.
* Les fichiers de tuiles vectorielles sont généralement plus petits que ceux de tuiles raster étant donné qu'ils ne stockent que des données géométriques et leurs attributs.
* Les tuiles vectorielles nécessitent moins de bande passante pour être transferées car seules les données necessaires sont transmises au client. Ce qui est un avantage decisif pour les applications mobiles ou l'utilisation dans des zones avec une connectivité limitée à internet.
* Les tuiles vectorielles permettent une forte interactivitée et des rendus en temps réel. Les utilisateurs peuvent pleinnement intéragir avec les fonctionnalités des cartes, comme faire des requêtes dynamiques ou modifier les apparences, ce qui étend le domaine des possibles.

### Cas d'utilisation

Le choix entre les tuiles raster ou vectorielles dépend de chaque cas d'utilisation et des contraintes du projet. Voici des scénarios dans lesquels chaque types de tuiles excellent:

**Tuiles raster**

* Des cartes esthétiquement détaillées, telles que des cartes topographiques ou des images satellites.
* Des cartes statiques, ne nécessitant aucune intéraction ou mise à jour fréquente.
* Tous les cas d'utilisations dans lesquels les données sont relativement stables et ne sont pas sujet à des mises à jour fréquentes ou des modifications de l'apparence.

**Tuiles vectorielles**

* Des cartes dynamiques, intéractives et pleinnement personnalisables, adaptés pour des styles définis par des utilisateurs.
* Adaptés pour être utilisées par des applications mobiles, dans des zones avec une connexion limitée à internet ou de faibles capacités de stockage.j
* Des cartes avec des données fréquemment mis à jour, où les modifications doivent être visibles en temps réel.

Chaque solution dispose de ses avantages et incovénients en fonction du cas d'utilisation. Les tuiles raster sont plus adaptés à la visualisation de cartes statiques et detaillées tandis que les vectorielles excellent pour l'utilisation de cartes dynamiques et optimisées. Comprendre les subtilités de chaque approche vous permet de choisir, en connaissance de cause, quel format de tuile est le plus adapté à votre besoin.

## L'API/librairie

Il n'y a aucune librairie canonique: vous pouvez choisir celle qui vous convient le mieux. Les deux librairies JavaScript les plus populaires pour afficher des données OSM sont:

* OpenLayers – puissant et ayant fait ses preuves

* Leaflet – léger et simple d'utilisation

Des API sont par ailleurs disponible pour les plateformes mobiles, telles que [Route-Me](https://github.com/route-me/route-me){: target=blank} (iOs) et [osmdroid](https://github.com/osmdroid/osmdroid){: target=blank} (Android).

## La licence

Contrairement à des fournisseurs de données commerciaux, OpenStreetMap est `open data`. Les données géographiques sont librement accessibles, copiables et modifiables. OSM est sous l'[Open Database Licence](http://opendatacommons.org/licenses/odbl/summary/){: target=blank}.

Vos obligations sont les suivantes:

* L'attribution. Vous devez créditer OpenStreetMap lors de l'utilisation de ses données. Voir les [directives relatives aux droits d'auteur de OSM](http://www.openstreetmap.org/copyright){: target=blank}.

* Share-Alike. Si vous utilisez ou produisez une version adaptée des données de OSM, vous devez l'offrir sous la licence ODbL.
