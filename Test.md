# Test de l'application

## Exemple d'un jeu test ne prenant pas le format CSV en compte :

L'exemple du fichier csv suivant n'est pas fonctionnelle car il utilise le délimiteur `,` au lieu de `;`. 
Le bon formalisme d'un fichier csv est le suivant : `ANCE;Killian`

```
erreur,test
blabla,jean
```

```
app.bat -i ..\..\samples\test.csv
janv. 15, 2019 11:44:54 AM fr.ul.miage.helloPlus.App main
SEVERE: Erreur de lecture dans le fichier CSV
```

