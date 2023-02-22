# Résumé de la semaine
Lors de cette semaine, je me suis attardé au TP2 et à la création de `SleepDay` (type de données représentant un jour de sommeil) dynamique. J'ai aussi reprogrammé l'entièreté du gestionnaire de notifications en utilisant le plus performant, mais plus complexe à initialiser `flutter_local_notifications`.

## Création de `SleepDay` dynamique
La création de `SleepDay` se fait maintenant automatiquement (avec quelques bogues à vérifier). En d'autres mots, lorsque l'utilisateur s'endort et se réveille, l'application enregistre les données et les envoie vers un fichier `json`.

### Défis techniques
J'ai trouvé difficile la création dynamique, puisqu'elle m'a demandé de créer une instance `static` et `nullable` de `SleepDay`, donc, `SleepDay?`, car si l'utilisateur n'est pas entrain de dormir, cette instance devait être `null`, ce qui est impossible pour les valeurs `sleepTime` et `wakeTime` de base de `SleepDay`.

### Trois fonctions qui m'ont permis de le faire
![Fonctions de SleepDay](https://cdn.discordapp.com/attachments/952688734778839040/1077950351531053137/image.png)

`onWentToSleep` et `onAwakened` se font appeler au coucher et au réveil, ce qui est détecté par le gestionnaire de notifications.

## Utilisation de `flutter_local_notifications`
Ce plugin me permet, à l'instar de `awesome_notifications`, de récupérer les données lorsque l'utilisateur interagit avec les notifications et de passer un `payload`, qui me permettra de détecter le type de notification dont il s'agit. Dans mon cas, j'ai créé les catégories de notifications `sleep` et `wake`, et ai écrit mon code en fonction de pouvoir en créer d'autres sans problème.

### Défis techniques
Le gestionnaire de notifications à horaire s'est avéré beaucoup moins performant que celui d'`awesome_notifications`. On nous donne la possibilité d'envoyer une notification à chaque semaine, mais qu'à partir du moment présent. J'ai donc créé un `Timer` qui permet d'appeler une fonction après une certaine `Duration` que je calcule en faisant la différence entre maintenant et l'heure de coucher ou de lever.

![Timer](https://cdn.discordapp.com/attachments/952688734778839040/1077951741015892018/image.png)

`flutter_local_notifications` demande aussi d'envoyer des `NotificationDetails` demandant beaucoup d'initialisation à chaque envoi de notification, puisque le package permet d'envoyer des informations différentes pour Android, iOS, macOS, Linux et Windows. J'ai donc créé une classe `NotificationOptions` afin de les créer dynamiquement et de ne pas avoir à faire des conditions pour obtenir de l'information.

Constructeur de `NotificationOptions`
![NotificationOptions](https://cdn.discordapp.com/attachments/952688734778839040/1077964831556120666/image.png)

## Documentation du code
J'ai aussi commenté à documenter mon code, puisqu'il s'agit d'un des critères de remise. Je pense orienter ma documentation vers mes fichiers de classes de types de données plutôt que mes `widgets`. Pour moi, commenter des `widgets` reviendrait pas mal à commenter du HTML, ce que je considère un peu inutile (sauf pour identifier les grandes sections). Évidemment, je commenterai tout de même tout ce qui porte sur la logique du code.

### Exemples de documentation de méthodes

Méthode `addScheduled` du `NotificationController`
![addScheduled](https://cdn.discordapp.com/attachments/952688734778839040/1077952826778603642/image.png)

Constructeur de `TimeInterval`
![TimeInterval](https://cdn.discordapp.com/attachments/952688734778839040/1077962626119766058/image.png)

Classe abstraite `TimeSlept`
![TimeSlept](https://cdn.discordapp.com/attachments/952688734778839040/1077963493975789630/image.png)
