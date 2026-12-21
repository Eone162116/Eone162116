# Enguerrand Michon

Chercheur indépendant (Lyon) : inférence empirique en astrophysique sur données publiques, avec un accent sur ce qui rend un résultat crédible : pré-enregistrement, analyse à l'aveugle, calibration par simulation, et traçabilité exacte entre le code exécuté et le chiffre publié.

*Independent researcher (Lyon, France). Empirical inference on public astrophysical data, built around preregistration, blind analysis, simulation-based calibration and exact provenance from executed code to reported number. I publish only on GitHub.*

## Projets

| Dépôt | Question | État |
|---|---|---|
| [multiia-method](https://github.com/Eone162116/multiia-method) | Comment structurer un travail de recherche mené avec plusieurs IA pour qu'il ne puisse pas « sauver » une hypothèse après coup ? | Manuscrit de méthodes en brouillon (v0.5.x), quatre cas d'étude réels, dont deux échecs acceptés |
| [manga-ng-closure](https://github.com/Eone162116/manga-ng-closure) | Le gradient de variance cinématique mesuré dans 195 galaxies MaNGA est-il intrinsèque ou produit par l'instrument ? | Clos : un disque ordinaire le reproduit (règle B2 pré-enregistrée). Preuves gelées, vérifiables par hash avec `verify.py` |
| [wbt-gaia](https://github.com/Eone162116/wbt-gaia) | Les binaires larges de Gaia DR4 suivent-elles Newton ou MOND au-delà du rayon MOND ? | Pipeline pré-enregistré, gelé par tag ; analyse DR4 en cours, à l'aveugle (aucun résultat avant la levée) |

## Ce que ces dépôts montrent

**Savoir tuer sa propre hypothèse.** Sur 195 galaxies MaNGA DR17, j'ai mesuré un gradient radial positif de l'excès de variance cinématique (médiane n_g = +0,766, IC95 % [+0,617 ; +0,985], 154 galaxies sur 195 positives). Un forward model pré-enregistré, qui fait passer un disque ordinaire sans gradient intrinsèque par l'opérateur d'observation complet, reproduit n_g = +0,752. La règle d'arrêt fixée d'avance s'est déclenchée : la mesure n'est pas identifiable comme signal intrinsèque, et l'affirmation a été close, pas réparée. L'article correspondant a été refusé par MNRAS. Les preuves gelées sont dans `manga-ng-closure`, y compris ce qui manque : le fichier du pré-enregistrement B2 est perdu, son hash est connu. Le cas est analysé dans `multiia-method`, section 4.

**Analyse à l'aveugle de bout en bout.** `wbt-gaia` permute les vitesses entre paires avec une clé gardée hors du dépôt jusqu’au gel (S ≈ 0 par construction), refuse la levée si le code, la configuration, l'échantillon ou les simulations ont changé depuis, et a été répété intégralement sur Gaia DR3 (1189 paires, verdict pré-enregistré « non concluant ») avant d'être appliqué à DR4.

**Traçabilité.** Empreintes SHA-256 de chaque artefact gelé, tags Git annotés, fins de ligne imposées pour que les empreintes soient identiques d'une machine à l'autre, journal des incidents d'intégrité (y compris les miens : code exécuté différent du code archivé, références inventées par une IA puis retirées).

## Outils

Python (NumPy, SciPy, pandas, Matplotlib), requêtes ADQL/TAP sur des archives de plusieurs millions de lignes, simulations Monte-Carlo, tests de permutation et d'injection-récupération, Git.

## Méthode de travail

Je conçois les questions, les protocoles et les règles de décision, et je mène l'exécution avec plusieurs systèmes d'IA (Claude, ChatGPT, DeepSeek, Grok), sous un protocole qui sépare génération et vérification. Cet usage est déclaré dans chaque dépôt. Aucun de ces travaux n'a été reproduit indépendamment à ce jour.
