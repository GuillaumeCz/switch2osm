---
layout: docs
title: Utiliser les tuiles
lang: fr
---

# {{ title }}

Vous pouvez faire passer un site web à OpenStreetMap en moins d'une heure. Choisissez une API JavaScript et un fournisseur de tuile et c'est parti !Votre besoin est particulier ? Vous pouvez générer ou faire générer par un partenaire spécialiste vos propres tuiles.

## Le choix de l'API/librairie

Contrairement aux fournisseur commerciaux de cartes en ligne, OpenStreetMap n'impose et ne fournit pas pas de librairie JavaScript "officielle". Vous êtes maître quant au choix de la librairie. La plus populaire est Leaflet, une librairie open-source. OpenLayer 3, plus technique, est une bonne pioche aussi.

[Commencer avec Leaflet – une librairie web légère](/using-tiles/getting-started-with-leaflet.md)

[Commencer avec Openlayers – une librairie complète](/using-tiles/getting-started-with-openlayers.md)

## Le choix d'un fournisseur de tuiles

Mis à part pour des raisons limitées de tests, vous ne devriez pas utiliser les tuiles provenant de OpenStreetMap.org. OpenStreetMap est un projet communautaire et non lucratif qui n'a pas les moyens de mettre à disposition des tuiles pour de grands projets commerciaux. Vous devriez générer ou faire générer par un partenaire tiers vos propres tuiles à partir des données d'OSM.

### Les fournisseurs gratuits

Une liste est mise à disposition par le projet [Leaflet-provider](http://leaflet-extras.github.io/leaflet-providers/preview/), certaines ne sont pas gratuites (necessitent une clé API).

### Les fournisseurs payants

Voir la [liste](/providers.md). Ou apprenez en plus sur les méthodes de génération et d'hébergement de tuiles.
