# Résumé de la semaine
Durant cette semaine, j'ai beaucoup avancé mon TP2, complétant la plupart des diapositives et ai commencé à travailler sur le système de notifications.

## TP2
Bien que je ne sois pas encore certain du design de mon logo, j'ai continué à travailler sur mon diaporama et ai fini d'y intégrer toutes les composantes graphiques de mon application.

### Diapositive portant sur les différents types d'interface
![Page des interfaces](https://cdn.discordapp.com/attachments/952688734778839040/1075417933754400768/image.png)

### Diapositive portant sur la page `Schedules` spécifique
![Page Schedules](https://cdn.discordapp.com/attachments/952688734778839040/1075418105213353984/image.png)

## Système de notifications
J'ai aussi commencé à travailler sur un système de notifications. Maintenant, lorsqu'un horaire est assigné, l'utilisateur recevra une notification lui disant d'aller dormir à l'heure qui a été désigné par son horaire. Il peut accepter, ce qui ne fera rien parce que la fonctionnalité n'est pas encore implémentée. En revanche, s'il refuse, il recevra une nouvelle notification dans 30 minutes lui rappelant d'aller dormir.

La prochaine étape consistera à enregistrer l'heure à laquelle l'utilisateur est réellement aller se coucher et à envoyer une alarme lorsque c'est l'heure de se réveiller.

### Défis techniques
L'implémentation d'un système de notifications s'est avérée très difficile, puisque j'ai du modifier des préférences iOS dans les fichiers `Swift` du projet

![Fichier Swift](https://cdn.discordapp.com/attachments/952688734778839040/1075424626450116689/image.png)

J'ai aussi dû comprendre par moi-même le fonctionnement de `awesome_notifications` puisque la documentation date de la version `0.6.2` et que la version la plus récente avec plus de fonctionnalités est la version `0.7.4` qui change beaucoup de choses au `package`. Il s'agit aussi généralement d'un `package` peu utilisé, donc peu de personnes en parlent.

![Classe Notifications](https://cdn.discordapp.com/attachments/952688734778839040/1075424901801971732/image.png)

### Lorsqu'on reçoit une notification
![Recevoir une notification](https://cdn.discordapp.com/attachments/952688734778839040/1075420033649483797/image.png)

### Les options lorsqu'on la fait glisser vers le bas
![Options de la notification](https://cdn.discordapp.com/attachments/952688734778839040/1075420085642084404/image.png)

## Limitations techniques

### Alarmes sur iOS
Lors de la programmation du système de notifications, je me suis rendu compte qu'il me serait impossible d'ajouter des alarmes sur iOS puisque Apple empêche les développeurs de le faire, n'autorisant que certaines applications autorisées, ce qui demande, au minimum, un compte Apple Developpers à 99$/an. Je me limiterai donc à envoyer une notification de réveil sur iOS et implémenterai complètement le système d'alarmes sur Android.

### Types de notifications sur iOS
Les types de notification pouvant être envoyés sur iOS sont aussi restreints. J'aurais aimé pouvoir envoyer une notification avec deux boutons directement sur la notification, plutôt que d'avoir à demander à l'utilisateur de glisser vers le bas afin d'accéder aux options. Malheureusement, je n'ai pas été capable de trouver un `package` permettant ces fonctionnalités. Si j'ai le temps, je réessaierai avec le package `flutter_local_notifications` qui est plus difficile à utiliser, mais a un plus grand potentiel plutôt que d'utiliser `awesome_notifications` que j'utilise présentement.

## Meilleure interface dans `Schedules` et `NewSchedule`
En utilisant l'application, je me suis rendu compte que l'interface de ces deux pages n'était pas optimale. 

### Retrait de l'horaire d'un jour de la semaine
Notamment, on ne pouvait pas retirer un horaire d'un jour de la semaine sans supprimer cet horaire. On peut maintenant double taper afin de le retirer.

### Modification/suppression d'un horaire
Je trouvais que mes cases d'horaire n'étaient pas optimales, les boutons étaient trop petits, tout était trop serré. Dorénavant, il n'y a plus de boutons directement sur les cases d'horaires. À la place, taper dessus permet la modification, et un bouton supprimer s'affiche en-bas. Je pense que cette façon de faire sera plus intuitive et rendra l'interface plus facile d'accès.

### Case horaire avant
![Case horaire avant](https://cdn.discordapp.com/attachments/952688734778839040/1075421642144104458/image.png)

### Case horaire après
![Case horaire après](https://cdn.discordapp.com/attachments/952688734778839040/1075421698876264468/image.png)

### Nouvelle interface de `NewSchedule`
![NewSchedule améliorée](https://cdn.discordapp.com/attachments/952688734778839040/1075421756669571082/image.png)

## Débogage de `TimeInterval`
À ma surprise, la classe `TimeInterval` ne fonctionnait pas correctement et décalait toutes mes données de manière inversement proportionnelle vers la droite (donc leurs « ajoutait » du temps). 

J'ai donc réécrit la classe au complet en faisant des meilleures pratiques et en m'assurant d'obtenir les bonnes données.

Le problème était que mes méthodes de calcul de différence de temps et de conversion de `TimeOfDay` vers `double` et autre ne convertissaient pas adéquatement, et que le calcul englobant le passage de 23:59 vers 00:00. Pour un ordinateur, 1h du matin est plus petit que 23h du soir, alors que 1h du matin se produit après dans mon cas. 

![Constructeur de TimeInterval](https://cdn.discordapp.com/attachments/952688734778839040/1077962068671602862/image.png)