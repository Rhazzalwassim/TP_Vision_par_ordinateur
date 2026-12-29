# TP de vision par ordinateur

Travaux pratiques du module **Vision par ordinateur**, réalisés en Python avec OpenCV, NumPy, scikit-image, scikit-learn et PyTorch. Chaque notebook contient le code, les résultats et les réponses aux questions.

## Contenu

| Notebook | Thème | Notions abordées |
|---|---|---|
| [TP1](TP1_Manipulation_images.ipynb) | Manipulation et amélioration des images | Canaux RVB, négatif, histogramme, correction gamma, égalisation |
| [TP2](TP2_Bayer.ipynb) | Acquisition couleur et dématriçage Bayer | Mosaïque RGGB, interpolation bilinéaire, quantification, exposition et gain |
| [TP3](TP3_Filtrage.ipynb) | Filtrage et débruitage | Bruits gaussien et poivre et sel, filtres moyenneur, gaussien et médian, MSE, PSNR, SSIM |
| [TP4](TP4_Primitives.ipynb) | Extraction des primitives | Contours, Canny, K-means, seuillage d'Otsu, masquage des couleurs |
| [TP6](TP6_Caracteristiques_Classification.ipynb) | Caractéristiques et classification | LBP, GLCM, gradients et SIFT simplifié, Harris, SVM, ondelettes de Haar |

## Quelques résultats

### Débruitage (TP3)

| Bruit | PSNR sans filtre | Meilleur filtre | PSNR après filtrage |
|---|---|---|---|
| Gaussien | 22,42 dB | Gaussien 5 × 5, σ = 1 | 27,99 dB |
| Poivre et sel | 17,85 dB | Médian 5 × 5 | 27,83 dB |

![Synthèse du débruitage](Resultats/TP3/synthese.png)

### Classification de chiffres par SVM (TP6)

Jeu de données `load_digits` de scikit-learn : 1 797 images de 8 × 8 pixels.

| Descripteur | Précision sur le test | Validation croisée |
|---|---|---|
| LBP global (10 valeurs) | 36,11 % | 40,23 % |
| LBP par blocs (40 valeurs) | 79,72 % | 78,30 % |
| Pixels bruts (64 valeurs) | 99,44 % | 99,11 % |

## Organisation du dépôt

```text
.
├── Images/       image source du TP1
├── Resultats/    figures et tableaux produits, classés par TP
└── TP*.ipynb     notebooks
```

## Exécution

Les notebooks ont été exécutés avec Python 3.11.

```bash
git clone https://github.com/Rhazzalwassim/TP_Vision_par_ordinateur.git
cd TP_Vision_par_ordinateur
pip install notebook numpy pandas matplotlib opencv-python scikit-image scikit-learn torch
jupyter notebook
```

Le GPU est facultatif : les notebooks fonctionnent aussi sur processeur. Lors d'une nouvelle exécution, les TP1 à TP4 enregistrent leurs figures dans des dossiers `resultats_TP1` à `resultats_TP4`, créés à côté des notebooks.
