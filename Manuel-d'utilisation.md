# Manuel d'utilisation de l'application

## Prérequis avant utilisation
Cette application a été developpée pour fonctionner avec Java 8, il vous faut donc vous assurez que vous ayez bien JDK 8 d'installé. Sinon vous pouvez le télécharger sur le lien suiviant [JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Exemple d'utilisation

Le format CSV accepté par l'application **NOM;PRENOM**
```
#NOM;PRENOM
AUBRY;RODOLPHE
CALLEY;NICOLAS
CANTE;BENOIT
```

### Exemple de test :

Pour lancer l'application en cli, vous devez vous rendre à l'emplacemenent de l'exécutable `app.bat` qui se trouve dans le dossier `/scripts/bin/app.bat`. \
Il faut ensuite préciser le paramètre `-i` lors de l'exécution de la commande et ainsi que l'emplacement d'un fichier CSV. \
Vous trouverez un fichier d'exemple dans le dossier : `/samples/nom.csv`

Voici un exemple du fonctionnement de l'application : 

```
app.bat -i ..\..\samples\nom.csv
Hello AUBRY RODOLPHE !
Hello CALLEY NICOLAS !
Hello CANTE BENOIT !
Hello CLADT LAURENE !
Hello DIALLO ABDOULAYE !
Hello DOLET MAXIME !
Hello FERRY EMELINE !
Hello GENG ALEXIS !
```


