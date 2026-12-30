---
title: Préambule
sidebar_label: Préambule
sidebar_position: 0
---

# Préambule

Un site qui marche pour 10 personnes ne marche pas forcément pour 10 millions. Cette section explique **comment les grands sites tiennent debout**, et avec quels outils on installe et on surveille leurs programmes.

## Comment lire cette section

1. [Gérer un très grand nombre de requêtes](#/docs/infrastructure-montee-en-charge) : la répartition de charge, le cache, et tout ce qui soulage une base de données.
2. [Docker et Kubernetes](#/docs/infrastructure-docker-kubernetes) : mettre un programme dans une boîte, puis faire travailler des centaines de boîtes ensemble.

Lire d’abord la page sur [les API](#/docs/serveurs-api) aide beaucoup, car on y suit une requête du début à la fin. Ici, on en suit des millions.

## Le mot infrastructure

> L’**infrastructure**, c’est tout ce qui se trouve sous un programme pour qu’il fonctionne : les machines, le réseau qui les relie, et les outils qui les pilotent.

Dans une ville, l’infrastructure, ce sont les routes, l’eau et l’électricité. Personne n’y pense quand tout va bien, et tout le monde en parle dès que ça s’arrête.
