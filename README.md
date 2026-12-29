# Adaptation de DeepKEGG au cancer du rein (TCGA-KIRC)

Ce dépôt présente une adaptation de la méthodologie d'intégration multi-omique interprétable **DeepKEGG** (*Lan et al., Briefings in Bioinformatics, 2024*) à une autre pathologie : le **carcinome rénal à cellules claires (TCGA-KIRC)**.

> **Note importante :** Conformément aux bonnes pratiques de partage sur GitHub, **aucune donnée brute (dataset) n'est incluse** dans ce dépôt. Seuls les liens officiels permettant de télécharger les données sont fournis ci-dessous.

---

## Référence de l'article original

- **Titre :** *DeepKEGG: a multi-omics data integration framework with biological insights for cancer recurrence prediction and biomarker discovery*
- **Auteurs :** Wei Lan, Haibo Liao, Qingfeng Chen, Lingzhi Zhu, Yi Pan, Yi-Ping Phoebe Chen
- **Revue :** *Briefings in Bioinformatics*, 2024, 25(3), bbae185
- **DOI :** https://doi.org/10.1093/bib/bbae185
- **Dépôt officiel :** https://github.com/lanbiolab/DeepKEGG

---

## Sources de données (liens uniquement)

Les jeux de données ne sont pas redistribués dans ce dépôt. Pour reproduire les analyses, téléchargez les fichiers **TCGA-KIRC** depuis les portails officiels suivants :

- **TCGA Pan-Cancer (UCSC Xena Browser)** — expression génique (mRNA), miRNA, mutations somatiques (SNV), CNV (gene-level ASCAT3), données cliniques et de survie :
  https://xenabrowser.net/datapages/
- **NCI Genomic Data Commons (GDC Data Portal)** — données cliniques et omiques TCGA-KIRC :
  https://portal.gdc.cancer.gov/
- **KEGG Pathway Database** — voies biologiques et relations gènes/miRNAs–pathways :
  https://www.kegg.jp/
- **DIANA-miRPath v3.0** — associations miRNAs–pathways KEGG :
  https://dianalab.e-ce.uth.gr/html/mirpathv3/

Placez les fichiers téléchargés dans le dossier `data/` (ignoré par `.gitignore`).

---

## Structure du dépôt

```text
deepkegg-kirc-adaptation/
├── README.md                              # Documentation du projet
├── .gitignore                             # Exclusion des données brutes et fichiers volumineux
├── requirements.txt                       # Dépendances Python
├── data/
│   └── README.md                          # Instructions et liens de téléchargement des datasets
├── notebooks/
│   └── multi_omics_kirc_analysis.ipynb    # Notebook principal d'analyse et de modélisation
└── results/
    ├── performances.csv                   # Résultats quantitatifs des expériences
    ├── cindex.png                         # Comparaison des indices de concordance (C-index)
    ├── importance.png                     # Importance des variables / biomarqueurs
    ├── km.png                             # Courbes de survie Kaplan-Meier
    └── figures/                           # Figures complémentaires issues du notebook
        ├── fig_14_1.png
        ├── fig_16_0.png
        └── fig_16_1.png
```

---

## Installation et utilisation

1. Cloner le dépôt :
   ```bash
   git clone <url-du-depot>
   cd deepkegg-kirc-adaptation
   ```

2. Installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```

3. Télécharger les fichiers **TCGA-KIRC** depuis les liens ci-dessus et les placer dans `data/`.

4. Ouvrir et exécuter `notebooks/multi_omics_kirc_analysis.ipynb`.
