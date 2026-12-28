# Roméo DJOMAN

**Bioinformaticien junior · Génomique végétale et humaine · Développement logiciel scientifique**

Biologiste diplômé d’AgroParisTech et concepteur développeur d’applications certifié, je travaille sur deux questions complémentaires. Comment vérifier que les données répondent à une question biologique ? Comment rendre ces vérifications reproductibles ?

À l’INRAE, j’ai modélisé sous R des cinétiques d’inhibition en phytopathologie. Chez HM.CLAUSE, j’ai étudié la résistance génétique de la mâche par des analyses GWAS et QTL avec R et PLINK. Chez MKG Consulting, j’ai développé des traitements de données en Python et SQL.

[LinkedIn](https://www.linkedin.com/in/romeodjoman) · [Me contacter](mailto:romeo.djoman@outlook.fr)

## Études RNA-seq en cours

### [Cancer du sein triple négatif · Réponse au paclitaxel et à l’afatinib](https://github.com/romeoDjoman/tnbc-drug-response-rnaseq)

Que change l’ajout d’afatinib au paclitaxel dans les cellules MDA-MB-231 ? En examinant les métadonnées de GSE199779, j’ai obtenu **34 champs pour 28 colonnes**. Des virgules figuraient à l’intérieur de valeurs entre guillemets. Avec le module `csv` de Python, j’ai pu lire correctement les 16 enregistrements et vérifier la répartition des échantillons entre les quatre traitements.

- **Domaine métier** — Bioinformatique en oncologie · Analyse de données transcriptomiques
- **Compétences mobilisées** — Python, Bash, lecture de fichiers CSV, contrôle des identifiants SRA et BioSample, vérification du plan expérimental

### [Cacaoyer · Réponse des feuilles au déficit hydrique](https://github.com/romeoDjoman/cacao-drought-rnaseq)

Pour comparer des feuilles prélevées au même moment, j’ai sélectionné dans le *Cacao Gene Atlas* **six échantillons prélevés à 5 h**, trois par condition. J’ai relié chaque échantillon à son identifiant de séquençage et vérifié son appartenance au groupe arrosé ou privé d’arrosage.

- **Domaine métier** — Bioinformatique végétale · Recherche agronomique
- **Compétences mobilisées** — Linux, Bash, `awk`, expressions régulières, filtrage des métadonnées NCBI SRA, traçabilité des échantillons

Pour ces deux études, j’ai vérifié les métadonnées. Le contrôle qualité des lectures et l’analyse d’expression différentielle restent à réaliser.

## Outils d’analyse de séquences

### [FastQ Explorer · Distribution des longueurs de lectures](https://github.com/romeoDjoman/pipeline-fastq-explorer)

J’ai automatisé le comptage des lectures et l’extraction de leurs longueurs à partir d’un fichier FASTQ non compressé. Le script R utilise le tableau CSV obtenu pour produire un histogramme.

- **Domaine métier** — Bioinformatique NGS · Analyse exploratoire des données de séquençage
- **Compétences mobilisées** — Bash, `awk`, format FASTQ, export CSV, R, visualisation avec ggplot2

### [FASTA Analyzer · Vérification de séquences d’ADN](https://github.com/romeoDjoman/fasta-analyzer)

J’ai développé un outil qui calcule la longueur et le pourcentage de GC de chaque séquence. Sur quatre séquences de test, il signale les trois caractères inattendus introduits dans l’une d’elles.

- **Domaine métier** — Développement logiciel bioinformatique · Qualité des données génomiques
- **Compétences mobilisées** — Python, lecture de fichiers FASTA, validation des entrées, calcul d’indicateurs et tests sur données d’exemple

### [Rosalind · Exercices de programmation en Python](https://github.com/romeoDjoman/python-bioinformatics-rosalind)

Je résous des problèmes d’algorithmique sur des séquences biologiques. Pour comparer leur teneur en GC, j’ai écrit une fonction qui associe chaque identifiant FASTA à sa séquence, même lorsque celle-ci occupe plusieurs lignes.

- **Domaine métier** — Bioinformatique · Algorithmique des séquences
- **Compétences mobilisées** — Python, fonctions, dictionnaires, lecture ligne par ligne et comptage de nucléotides

## Applications scientifiques et gestion de données

### [GenoTrack-LIMS · Traçabilité des échantillons de laboratoire](https://github.com/romeoDjoman/genotrack-lims-api)

L’API permet de remonter d’un échantillon dérivé à son échantillon d’origine, par exemple d’un extrait d’ADN à la feuille prélevée. Un journal d’audit conserve l’historique des opérations.

- **Domaine métier** — Informatique de laboratoire (LIMS) · Ingénierie des données biologiques
- **Compétences mobilisées** — Java, Spring Boot, PostgreSQL, modélisation des relations entre échantillons, journalisation avec Spring Data JPA

### [PhytoMarker-DB · Recherche de plantes et suivi des généalogies](https://github.com/romeoDjoman/phytomarker-db-back)

L’API permet de rechercher des plantes en combinant plusieurs critères et de reconstituer la généalogie d’une plante à partir de son identifiant.

- **Domaine métier** — Développement logiciel scientifique · Gestion des données de sélection végétale
- **Compétences mobilisées** — Java, Spring Boot, API REST, PostgreSQL, requêtes multicritères avec JPA et représentation des liens de parenté

_Dernière mise à jour le 28 décembre 2026._
