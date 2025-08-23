---
layout: docs
title: Héberger vos propres tuiles
lang: fr
---

# {{ title }}

Utiliser les tuiles d'un partenaire tiers représente la méthode la plus simple, et la plus claire en terme de tarification, pour passer à OpenStreetMapVous pouvez tout autant, si vous souhaitez prendre votre destin en main, choisir de générer et héberger vos propres tuiles. La section ci-dessous explique comment faire.

![raw osm data](/assets/img/raw-osm-data.webp){ data-title="Raw OSM data" data-description="Raw OpenStreetMap data with the default map paint style in JOSM, retrieved via OSM API for editing. https://www.openstreetmap.org/#map=16/18.0253/-63.0485" } | ![tile server](/assets/img/vector_tiles_pyramid_structure_window.webp){ data-title="Map tiles pyramid" data-description="Each zoom level of the map is cut into small parts called tiles. Usually, the size of one tile is 256×256 pixels." } | ![map usage](/assets/img/map-usage.webp){ data-title="Tiles are served in your website" data-description="The tiles prepared by your tile server are then displayed in the client's web browser or other application." }
:--:|:--:|:--:
:simple-openstreetmap: :material-database-import: Données OpenStreetMap brutes | :material-server: :material-checkerboard-plus: Votre propre serveur fournisseur de tuiles | :fontawesome-solid-users: :octicons-browser-16: Utilisateurs navigant sur votre site web

## En ai-je besoin ?

Générer et héberger des tuiles nécessite des configurations materielles particulières, tout particulièrement si vous avez besoin d'une couverture mondiale et des mises à jour fréquentes.

Si vous choisissez d'héberger vous mêmes vos tuiles, nous recommandont l'utilisation de [Ubuntu Linux](https://ubuntu.com/){: target=_blank} ou [Debian](https://www.debian.org/releases/){: target=_blank}

## Les options

1. Installez [Debian 12](manually-building-a-tile-server-debian-12.md), [Ubuntu 24.04](manually-building-a-tile-server-ubuntu-24-04-lts.md), or [Debian 11](manually-building-a-tile-server-debian-11.md) sur votre machine.

2. Utilisez [docker](using-a-docker-container.md).

## Configurations materielles requises

L'hébergement de vos propres cartes est une tache intensive. En fonction de la taille de la zone que vous choisissez de générer ainsi que le traffic attendu, les configurations materielles requises peuvent varier. En général, il faut entre 10 et 20 Go de stockage, 4Go de mémoire et un processeur dual-core moderne pour une zone de la taille d'une ville moyenne. Pour le monde entier, il va falloir 1To de stockage rapide, 24Go de mémoire et un processeur quad-core.

Nous recommandont d'utiliser des extraits de données OpenStreetMap, par exemple une ville, une région ou un petit pays, plutôt que de passer une semaine à importer le monde entier (planet.osm) pour rien car les configurations materielles ne sont pas conformes. Des extraits sont disponibles en téléchargement:

* [Geofabrik](https://download.geofabrik.de/){: target=_blank} (pays et provinces)
* [Protomaps Extracts](https://protomaps.com/extracts){: target=_blank} (villes et petits pays mis à jour en permanence)
* [download.openstreetmap.fr](https://download.openstreetmap.fr/){: target=_blank}

## Outils

Nous utilisons une série d'outils pour la génération et l'hébergement des tuiles.

**Apache** met à disposition un serveur front-end qui traiter les requêtes de votre navigateur web et les transmet à mod_tile. Le serveur web Apache peut être utilisé pour héberger des contenus webs statiques comme le HTML, JavaScript ou CSS.

Une fois que Apache traite les requêtes de l'utilisateur web et les transmet à mod_tile, celui-ci vérifie si la tuile demandée à déjà été générée et est prête à l'emploi ou si il faut la construire. Dans le premier cas, il la renvoie directement au client. Dans le second, il ajoute la requête à une liste de "demandes de génération" qui sera executée par un générateur de tuiles avant d'être renvoyée au client.

Nous utilisons **Mapnik** pour la génération de tuiles. Son rôle est d'analyser la liste de "demandes de génération", d'extraire des données de sources differentes en fonction de la demande, de construire la tuile et d'enfin la renvoyer au client.

Pour la génération, les données d'OpenStreetap sont stockées dans une base de données **PostgreSQL** créée avec l'outil **osm2pgsql**. Cela permet un accès efficace aux données géographiques de OpenStreetMap. Il est possible de conserver des données à jour dans une base PostgreSQL en utilisant un flux de fichiers de differences, générés toutes les 60 secondes par le serveur principal d'OpenStreetMap.
