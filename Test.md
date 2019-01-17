# Test de l'application

## Exemple d'utilisation

Le format CSV accepté par l'application **NOM;PRENOM**
```
#NOM;PRENOM
AUBRY;RODOLPHE
CALLEY;NICOLAS
CANTE;BENOIT
```

Exemple de test : 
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

Exemple d'un jeu test ne prenant pas le format CSV en compte :

```
erreur,test
blabla,jean
```

```
app.bat -i ..\..\samples\test.csv
janv. 15, 2019 11:44:54 AM fr.ul.miage.helloPlus.App main
SEVERE: Erreur de lecture dans le fichier CSV
```

