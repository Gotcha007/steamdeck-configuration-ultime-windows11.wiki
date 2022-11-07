## Informations sur l'installation de Windows 11 et questions courantes
***
Actuellement, la version recommandée de Windows 11 est 22H2.

La méthode recommandée pour installer Windows est soit de l'installer sur le disque dur interne, soit de connecter un disque dur externe.

L'utilisation d'un lecteur flash microSD ou USB n'est PAS recommandée pour l'installation de Windows. Vous pouvez en savoir plus à ce sujet sur [la page d'accueil](https://github.com/Gotcha007/steamdeck-configuraton-ultime-windows11/wiki#pourquoi-tourner-windows-sur-une-microsd-est-une-mauvaise-id%C3%A9e).

### Quelle version exacte de Windows dois-je prendre ?
***
En général, nous recommandons la version standard de Windows 11, que vous pouvez obtenir auprès de Microsoft en cliquant [ici](https://www.microsoft.com/en-us/software-download/windows11?9d47a9e1-e53b-49a1-92ca-a647d62dc410=True).

### Qu'en est-il d'un 'debloat script', ou d'une installation personnalisée de Windows toute faite comme Ghost Spectre?
***
Nous ne pouvons pas recommander une version personnalisée de Windows avec un 'debloat script' pour deux raisons :

* Les versions personnalisées de Windows que vous pouvez télécharger violent les conditions de redistribution de Microsoft.
* Elles laissent souvent de côté des fonctionnalités importantes dont vous pourriez avoir besoin plus tard, ou peuvent causer des problèmes inattendus de compatibilité avec les jeux, ce qui rend difficile le dépannage du problème exact.

### YouTube Tutorial for Dual Boot
***
* **NOTE** : vous aurez besoin d'au moins 1 clé USB (le tutoriel en utilise 2, une pour G-Parted et une pour Windows, mais vous pourriez utiliser 1 clé et compléter la partie G-Parted du tutoriel, puis flasher Windows après) -- et vous devriez utiliser une souris et un clavier connectés au SteamDeck, ou vous allez avoir du mal à ajuster la taille de la partition :
[Dual boot facile de Steam OS et Windows 11](https://www.youtube.com/watch?v=4oHFMiJ-2bY) (en anglais pour le moment)

### Pilotes officiels de Valve pour le SteamDeck
***
Après avoir installé Windows, installez les derniers pilotes de Valve. Suivez toutes leurs instructions, situées ici :

[Steam Deck - Ressources Windows](https://help.steampowered.com/en/faqs/view/6121-ECCD-D643-BAA8)

### Pilotes supplémentaires à prendre en compte
***
Bien qu'ils ne proviennent pas officiellement de Valve, il s'agit de mises à jour officielles des pilotes pour le matériel qui se trouve dans le SteamDeck et ils peuvent offrir de meilleures performances/stabilité
* **REMARQUE** : si vous êtes sous Windows 11 22H2, l'exécution d'une mise à jour de Windows devrait récupérer et installer les pilotes énumérés ci-dessous :

[AMD Trusted Execution Environment (Driver PSP)](https://www.catalog.update.microsoft.com/Search.aspx?q=VEN_1022%26DEV_1649)

[Drivers Microsoft pour la microSD](https://www.catalog.update.microsoft.com/Search.aspx?q=VEN_1217%26DEV_8621)

[Drivers Microsoft pour le Wifi](https://www.catalog.update.microsoft.com/Search.aspx?q=Realtek+8822CE+Wireless+LAN+)

Passez à la page suivante du wiki : 1.1 Taille de la mémoire tampon UMA