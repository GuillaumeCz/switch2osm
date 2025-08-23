---
layout: page
title: Autres Usages
lang: fr
---

# {{ title }}

Nous nous sommes concentrés sur les tuiles mais étant donné que OpenStreetMap vous donne – uniquement – accès aux données brutes, vous pouvez construire n'importe quel emplacement ou application géographique. Voici les points de départ les plus communs; une liste complète est disponible dans le [Wiki OpenStreetMap](http://wiki.openstreetmap.org/wiki/Frameworks){: target=_blank}

## Outils communs

* [Osmosis](https://wiki.openstreetmap.org/wiki/FR:Osmosis){: target=_blank} est une application Java polyvalente permettant d'importer des données OpenStreetMap dans une base de données. La plupart des applications basées sur des données d'OpenStreetMap, utilisent Osmosus d'une façon ou d'une autre 
* [Osmium](http://wiki.openstreetmap.org/wiki/Osmium){: target=_blank} est un framework flexible, gagnant en popularité, qui offre une alternative hautement configurable à Osmosis.
* [Mapbox Studio](https://www.mapbox.com/mapbox-studio/){: target=_blank} est une suite d'outils permettant de produire des 'tuiles vectorielles' qui peuvent être rendues autant du coté serveur que client.

## Services de géocodage

* [Gisgraphy](https://www.gisgraphy.com){: target=_blank} est un géocodeur open-source, en ligne et hors ligne, fournissant API et services webs avec de l'autocompletion, de l'interpolation, des fonctionnalités de recherche de localisation avancées. Il propose par ailleurs des méthodes d'imports depuis OpenStreetMap, Openadrresses, Geoname, et bien plus.
* [Nominatim](https://nominatim.org){: target=_blank} est le logiciel à la base du système de géocodage (nom de lieu ↔ lat/long) de OpenStreetMap.
* [OpenCage](https://opencagedata.com/){: target=_blank} fourni une API de géocodage agrégeant les données de Nomatim ainsi que multiples autres données ouvertes.
* [OSMNames](https://osmnames.org/){: target=_blank} - des listes de noms de lieux, avec bbox et hierarchie, provenant de OpenStreetMap qui sont téléchargeables et prêt à l'emploi pour le géocodage.

## Systèmes et services de calcul d'itinéraire

* [OSRM](http://project-osrm.org/){: target=_blank} est un système de navigation rapide, conçu pour les données OSM.
* [Graphhopper](https://github.com/graphhopper/graphhopper/){: target=_blank} est un système de navigation en Java.
* [Valhalla](https://valhalla.readthedocs.io/en/latest/){: target=_blank}, un système de navigation en C++ conçu pour les véhicules routiers et les transports publics.
* [Valhalla](https://valhalla.readthedocs.io/en/latest/){: target=_blank} is a C++ routing engine for road vehicles and public transport.
* Des API de calcul d'itinéraires grand publics utilisant les données OSM sont fournies par [GraphHopper](https://www.graphhopper.com/products/){: target=_blank}, [MapQuest Open](http://open.mapquestapi.com/directions/){: target=_blank} et [Mapbox](https://www.mapbox.com/directions/){: target=_blank}.
* Des API plus spécifiques dont [CycleStreets cycle routing](https://www.cyclestreets.net/api/){: target=_blank} (Royaume-Uni et alentours)

## Librairies de cartes vectorielles (mobile)

* Pour Android: [MapLibre Android SDK](https://maplibre.org/projects/maplibre-native/){: target=_blank}, [Mapbox Android SDK](https://www.mapbox.com/android-sdk/){: target=_blank}, [mapsforge](http://mapsforge.org/){: target=_blank}, [Nutiteq Maps SDK](https://developer.nutiteq.com/){: target=_blank}, [Skobbler Android SDK](http://developer.skobbler.com/){: target=_blank}, et [Tangram ES](https://github.com/tangrams/tangram-es/){: target=_blank}.

* Pour iOs [MapLibre iOS SDK](https://maplibre.org/projects/maplibre-native/){: target=_blank}, [Mapbox iOS SDK](https://www.mapbox.com/ios-sdk/){: target=_blank}, [Nutiteq Maps SDK](https://developer.nutiteq.com/){: target=_blank}, [Skobbler iOS SDK](http://developer.skobbler.com/){: target=_blank}, et [Tangram ES](https://github.com/tangrams/tangram-es/){: target=_blank}.

## Librairies de cartes vectorielles (web)

* [MapLibre GL JS](https://maplibre.org/projects/maplibre-gl-js/){: target=_blank}, [Mapbox GL JS](https://www.mapbox.com/mapbox-gl-js/){: target=_blank} and [Tangram](http://tangrams.github.io/tangram/){: target=_blank} permettent l'utilisation de tuiles vectorielles basées sur les données d'OSM de façon performante avec WebGL.
