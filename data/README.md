# Sources locales

Les fichiers de ce dossier proviennent de data.gov.ma, à l'exception de la liste de stop words française issue de NLTK.

- `raw/metadata.json` : réponse CKAN du 23/12/2026, 100 résultats.
- `raw/catalogue.html` : page du catalogue téléchargée le 23/12/2026.
- `raw/sample.pdf` : Publications et recherches de l'Institution du Médiateur du Royaume, ressource bdc726e9-9ed6-4d4a-9c3f-f75df7b9f90f.
- `raw/sample.docx` : Activités programmées par l'Institut National des Beaux-Arts de Tétouan en 2022, ressource 2c5e05e4-2e0c-4973-95a5-6a41de6ee68e.
- `raw/stopwords_fr.txt` : corpus NLTK stopwords (français), https://github.com/nltk/nltk_data/tree/gh-pages/packages/corpora .
- `corpus.csv`, `processed.csv`, `scraped_datasets.csv` : résultats générés par les notebooks.

Les liens exacts des deux documents sont dans le notebook 01. Les métadonnées des 100 entrées indiquent une licence ODbL. Vérifier les droits applicables aux contenus des documents et aux extraits HTML avant toute publication. Le cache est inclus pour travailler localement mais ignoré par Git par défaut.
