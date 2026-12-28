# Roméo DJOMAN

**Bioinformaticien junior · Ingénierie des données de santé · Développement logiciel**

Je souhaite concevoir des pipelines d’analyse NGS et des logiciels pour les équipes de recherche en santé et dans l’industrie pharmaceutique. Ce qui m’intéresse particulièrement, c’est de rendre les analyses reproductibles pour qu’une équipe puisse les reprendre sur de nouveaux jeux de données.

Biologiste diplômé d’AgroParisTech et concepteur développeur d’applications certifié, j’ai développé des traitements de données en **Python et SQL** chez MKG Consulting. Aujourd’hui, j’utilise **Linux, Bash, Python et R** dans mes projets de bioinformatique. En oncologie, j’ai vérifié les métadonnées de 16 échantillons RNA-seq pour préparer l’étude de la réponse de cellules de cancer du sein triple négatif à deux traitements.

[LinkedIn](https://www.linkedin.com/in/romeodjoman) · [Me contacter](mailto:romeo.djoman@outlook.fr)

## Études RNA-seq en cours

### [Cancer du sein triple négatif · Réponse au paclitaxel et à l’afatinib](https://github.com/romeoDjoman/tnbc-drug-response-rnaseq)

**Bioinformatique en oncologie · Python · Bash · NCBI SRA**

Pour préparer la comparaison entre le paclitaxel seul et son association avec l’afatinib, j’ai vérifié les métadonnées de **16 échantillons de la lignée MDA-MB-231**. Un découpage par virgule produisait 34 champs au lieu de 28. Avec le module `csv` de Python, j’ai pu lire les valeurs entre guillemets et confirmer la présence de quatre échantillons par condition.

### [Cacaoyer · Réponse des feuilles au déficit hydrique](https://github.com/romeoDjoman/cacao-drought-rnaseq)

**Génomique végétale · Linux · Bash · awk**

J’ai sélectionné dans le *Cacao Gene Atlas* **six échantillons de feuilles prélevées à 5 h**, trois sur des plants arrosés et trois sur des plants privés d’arrosage. À l’aide d’expressions régulières, j’ai filtré les métadonnées du NCBI et relié chaque échantillon à son identifiant de séquençage SRA.

Dans les deux études, la vérification des métadonnées est terminée. Les prochaines étapes sont le contrôle qualité des lectures et l’analyse d’expression différentielle.

## Applications scientifiques et gestion de données

### [GenoTrack-LIMS · Traçabilité des échantillons de laboratoire](https://github.com/romeoDjoman/genotrack-lims-api)

**Informatique de laboratoire · Java · Spring Boot · PostgreSQL**

Pour suivre l’origine d’un échantillon, j’ai modélisé les relations entre les prélèvements et leurs dérivés. L’API permet ainsi de remonter **d’un extrait d’ADN à la feuille prélevée**. Un journal d’audit conserve l’historique des opérations avec Spring Data JPA.

### [PhytoMarker-DB · Recherche de plantes et suivi des généalogies](https://github.com/romeoDjoman/phytomarker-db-back)

**Sélection végétale · API REST · Java · Spring Boot · PostgreSQL**

J’ai développé une API qui permet de **rechercher des plantes selon plusieurs critères** et de reconstituer leur généalogie. Les spécifications JPA permettent de combiner les filtres choisis par l’utilisateur dans une même requête.

## Outils d’analyse de séquences

### [FastQ Explorer · Distribution des longueurs de lectures](https://github.com/romeoDjoman/pipeline-fastq-explorer)

**Analyse exploratoire de données NGS · Bash · awk · R · ggplot2**

J’ai automatisé le comptage des lectures et l’extraction de leurs longueurs dans un fichier FASTQ non compressé. À partir du tableau CSV obtenu, un script R génère **un histogramme de la distribution des longueurs**.

### [FASTA Analyzer · Vérification de séquences d’ADN](https://github.com/romeoDjoman/fasta-analyzer)

**Développement logiciel bioinformatique · Python · Format FASTA**

J’ai créé un outil qui calcule la longueur et la teneur en GC de chaque séquence d’ADN et signale les caractères inattendus. Pour tester ce contrôle, j’ai introduit trois caractères invalides dans une séquence parmi quatre. **L’outil a signalé les trois anomalies.**

### [Rosalind · Exercices de programmation en Python](https://github.com/romeoDjoman/python-bioinformatics-rosalind)

**Algorithmique des séquences · Python · Dictionnaires et traitement de chaînes**

Dans mes solutions aux exercices Rosalind, j’ai notamment écrit une fonction qui lit un fichier FASTA ligne par ligne et regroupe les fragments de chaque séquence sous son identifiant. Je peux ainsi comparer la teneur en GC de séquences réparties sur plusieurs lignes.

_Dernière mise à jour le 28 décembre 2026._
