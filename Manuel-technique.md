# Manuel technique

## Méthode de parsing du fichier CSV
Cette méthode permet de parser un fichier csv passé en entrée du FileReader.
Les commentaires du fichier CSV doivent être délimité par **#**.
Le délimiteur entre les champs est **;**.

```
         /**
	 * Méthod retournant le parse d'un CSV.
	 * @return
	 * @throws IOException
	 */
	public CSVParser buildCSVParser() throws IOException{
		CSVParser res = null;
		Reader in;
		in = new FileReader(filename);
		CSVFormat csvf = CSVFormat.DEFAULT.withCommentMarker('#').withDelimiter(';');
		res = new CSVParser(in, csvf);
		return res;
	}
```