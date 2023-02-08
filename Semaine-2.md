# Résumé de la semaine
Au cours de ce début de semaine, j'ai commencé à créer une nouvelle page pour mon site ainsi que créé les différents types de données nécessaires au fonctionnement de la page d'assignation d'horaires (soit `Weekday` et `Schedule`). J'ai aussi travaillé sur la fonctionnalité de glisser et relâcher de cette page.

# Page `NewSchedule`
![Image de la page de création d'horaires pop-up](https://cdn.discordapp.com/attachments/957462548008026212/1070182553320951918/image.png)
![Image de la page de création d'horaires](https://cdn.discordapp.com/attachments/922658530014679041/1070182609780473946/image.png)

# Styles
J'ai aussi commencé à apprendre la stylisation globale avec les `ThemeData` et les `ColorScheme` en Flutter, grâce à la [documentation Flutter](https://api.flutter.dev/flutter/material/ThemeData-class.html). 

![Code du ThemeData](https://cdn.discordapp.com/attachments/922658530014679041/1070183543629693029/image.png)

# OOP
La création des classes `Weekday` et `Schedule` m'a permis de renforcer mes connaissances en programmation orientée objet et avec l'API de gestion de fichiers Flutter, ce qui me sera très utile pour le reste de mon projet.

## Classe `Schedule`
![Classe Schedule](https://cdn.discordapp.com/attachments/922658530014679041/1070184217566253116/image.png)

## Fichier JSON généré par `Schedule`
![Fichier JSON Schedule](https://cdn.discordapp.com/attachments/922658530014679041/1070184494713282620/image.png)

# Optimisation des pages `Schedules` et `NewSchedule`

## Automatisation
Ces deux pages sont maintenant complètement optimisées afin de se mettre à jour automatiquement lorsque l'utilisateur ajoute/retire un horaire.

## Page `NewSchedule`
Les `Widgets` d'écriture de nom, de sélection de couleur et de sélection de temps sont tous fonctionnels. La seule fonctionnalité manquante pour ces pages s'agit de la possibilité d'ajouter une chanson d'après un lien Spotify. Je n'intégrerai pas cette fonctionnalité en priorité puisque l'application peut tout à fait fonctionner sans.

### `Widget` d'écriture de nom afin de nommer l'horaire
![Widget de sélection de texte](https://cdn.discordapp.com/attachments/922658530014679041/1070870317393793044/image.png)

### `Widget` de sélection de temps
![Widget de sélection de temps](https://cdn.discordapp.com/attachments/922658530014679041/1070870607513788456/image.png)

## Actions dans `Schedule` et `NewSchedule`
Pendant la fin de la semaine, j'ai debogué ces deux pages afin qu'elles fonctionnent complètement avec toutes les fonctionnalités que je voulais intégrer, sauf la chanson Spotify/alarme. On peut maintenant supprimer un horaire et le modifier. Faire une de ces deux actions modifiera aussi automatiquement les horaires appliqués dans les jours de la semaine.

### Application d'horaires
![Horaires appliqués](https://cdn.discordapp.com/attachments/922658530014679041/1072883033121751122/image.png)

### Lorsque supprimés, ils disparaissent des jours de la semaine
![Horaires supprimés](https://cdn.discordapp.com/attachments/922658530014679041/1072883280971575356/image.png)

