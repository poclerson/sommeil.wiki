# Résumé de la semaine
Lors de cette semaine, j'ai commencé à travailler sur la page `Stats` et à intégrer des données statiques dans celle-ci. Cela m'a demandé des notions plus poussées de OOP.

## Notions avancées
J'ai appris à utiliser les `extension` de classes, qui permettent de créer des méthodes sur des types natifs.
![Extension de TimeOfDay](https://cdn.discordapp.com/attachments/922658530014679041/1072883997480325191/image.png)

J'ai aussi dû faire du traitement compliqué afin d'afficher les `Day` de `Stats` dans le bon ordre et leur donner le bon décalage. J'ai appris à utiliser l'opérateur `%`.
![Création d'intervalles](https://cdn.discordapp.com/attachments/922658530014679041/1072884528324038686/image.png)

## Page `Stats`
J'ai presque terminé l'affichage dynamique de données dans `Stats`, bien que la récupération dynamique de données reste à faire (j'ai créé des données de test dans un fichier json). L'affichage ne permet présentement que de trier les statistiques de sommeil par semaine, bien que j'intégrerai plus tard le triage par mois et par six mois.

### Exemple de la page `Stats` (bordures bleues à fins de tests)
![Page Stats](https://cdn.discordapp.com/attachments/922658530014679041/1072885186611658832/image.png)

## Déboguage et optimisation de `Schedule` et `NewSchedule`
J'ai travaillé à faire en sorte que toutes les fonctionnalités marchent bien, même si les fichiers `schedules.json` et `weekdays.json` n'ont pas encore été créés, comme ce serait le cas lors d'une première ouverture de l'application.

En rendant le `schedule` de `Weekday` `nullable` et en obligeant ses propriétés, elles, à ne jamais être `null`, j'ai optimisé mon code et l'ai rendu plus intuitif. (Logiquement, un jour de la semaine peut ne pas avoir d'horaire. Par contre, une fois qu'un horaire est créé, ses propriétés sont définitivement assignées.) Ça m'a permis de vérifier beaucoup moins de choses, et donc, de retirer beaucoup de lignes de code.

## TP2
J'ai aussi commencé à travailler sur mon TP2, pensant notamment à un logo. 

### Logo de mon application de gestion de sommeil
![Logo](https://cdn.discordapp.com/attachments/952688734778839040/1075416835899539466/image.png)

J'ai aussi commencé à travailler sur ma présentation. Je me suis beaucoup inspiré des règles de style `MaterialApp` (le package de `Widgets` Flutter que j'utilise).
![Exemple de diapositive du TP2](https://cdn.discordapp.com/attachments/952688734778839040/1075417120034271343/image.png)

## Page `Settings`
La page des réglages est maintenant presque terminée. Il ne manquera plus que, si j'implémente cette fonctionnalité, de rajouter la possibilité de relier un compte Spotify. On peut changer l'objectif de sommeil, qui, d'ailleurs, affichera une alerte si celui-ci n'est pas respecté lorsqu'on essaie de créer un horaire.

### Page `Settings`
![Page Settings](https://cdn.discordapp.com/attachments/952688734778839040/1075422941203922964/image.png)

### Sélecteur de temps
![Sélecteur de temps](https://cdn.discordapp.com/attachments/952688734778839040/1075423295161249933/image.png)

## Thème clair
J'ai aussi pensé au design et ai travaillé sur l'intégration d'un thème clair.

### Exemples de pages avec le thème clair
![Page Schedules avec le thème clair](https://cdn.discordapp.com/attachments/952688734778839040/1075423599571238992/image.png)
![Page NewSchedule avec le thème clair](https://cdn.discordapp.com/attachments/952688734778839040/1075423850218651698/image.png)
![Page Settings avec le thème clair](https://cdn.discordapp.com/attachments/952688734778839040/1075423652021030962/image.png)