# Data Science I — Devoir final — Exercice 2

**Auteur :** Ruud Jean Gilles
**Cours :** Data Science I (CIN107), Université Quisqueya — Faculté des Sciences, de Génie et d'Architecture

## Exercice choisi

**Exercice 2 : L'électricité réduit-elle la mortalité des enfants ?**

## Question

Un responsable du ministère de la Santé affirme : « Les pays mieux électrifiés perdent moins d'enfants, donc électrifier suffit. » Les données appuient-elles cette phrase, et où se situe Haïti ?

## Source des données

Trois jeux de données **Our World in Data**, licence **CC BY 4.0** :

| Variable | Lien | Source originale | Unité | Période couverte |
|---|---|---|---|---|
| Accès à l'électricité | https://ourworldindata.org/grapher/share-of-the-population-with-access-to-electricity | Banque mondiale | % de la population | 1990–2024 |
| Mortalité des moins de 5 ans | https://ourworldindata.org/grapher/child-mortality | Gapminder (2015) ; UN IGME (2025) | décès pour 100 naissances vivantes | 1751–2024 |
| PIB par habitant (PPA) | https://ourworldindata.org/grapher/gdp-per-capita-worldbank | Eurostat, OCDE, FMI, Banque mondiale | $ internationaux constants de 2021 | 1990–2025 |

- **Date de téléchargement :** 21 décembre 2026
- **Ce que représente une ligne :** un pays (ou territoire), une année, une valeur
- **Année d'analyse :** 2021 (meilleure couverture conjointe des trois indicateurs)

## Comment exécuter ce notebook

1. Installer les dépendances : `pip install -r requirements.txt`
2. Les données sont déjà incluses dans le dossier `data/` (CSV + fichiers de métadonnées JSON téléchargés directement depuis Our World in Data).
3. Ouvrir `Exercice2_Electricite_Mortalite.ipynb` dans Jupyter ou Google Colab.
4. Exécution → Redémarrer le noyau et tout exécuter.

## Points de vigilance traités dans le notebook

- **Agrégats à exclure :** continents, groupes de revenu et zones de la Banque mondiale (codes `OWID_*` et `WB_*`).
- **Exception à ne pas rater : le Kosovo** (`OWID_KOS`). Son code commence comme ceux des agrégats, mais c'est un vrai territoire — il est gardé, puis exclu seulement parce qu'il lui manque une donnée pour 2021 (pas parce que c'est un agrégat).

## Conclusion (2–3 phrases)

Les pays mieux électrifiés ont, en moyenne, une mortalité des moins de 5 ans nettement plus faible, et cette relation reste statistiquement significative même en séparant les pays par niveau de richesse. Mais la pente de cette relation change selon le niveau de PIB par habitant, ce qui montre que la richesse d'un pays modère fortement ce lien : l'électricité seule ne suffit probablement pas à expliquer, ni à reproduire, les baisses de mortalité observées dans les pays riches. Haïti (47,2 % d'accès à l'électricité, 5,81 décès pour 100 naissances) fait légèrement mieux que ce que prédit la tendance mondiale pour son niveau d'électrification.

## Contenu du dépôt

- `Exercice2_Electricite_Mortalite.ipynb` — notebook complet, exécuté, avec tout le code et les sorties visibles
- `data/` — les trois fichiers CSV + métadonnées JSON d'Our World in Data, et le fichier nettoyé
- `rapport.pdf` — rapport court
- `requirements.txt` — bibliothèques utilisées et leurs versions
- Déclaration d'usage de l'IA — à la fin du notebook
