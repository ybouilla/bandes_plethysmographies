# Scripts pour l'étude de la respiration aux moyen de bandes de pléthysmographies.

## Introduction & contexte:
De nombreux dispositifs médicaux non invasifs sont aujourd'hui utilisés dans la prise en charge de la détresse respiratoire, tels que l'Optiflow (oxygénothérapie nasale à haut débit), les masques Venturi ou encore les systèmes de type Helmet. Cependant, il reste difficile de comparer objectivement ces différentes stratégies thérapeutiques, notamment en raison de la difficulté à mesurer le volume courant pendant leur utilisation. En effet, les méthodes conventionnelles de mesure du débit respiratoire, telles que la pneumotachographie, ne sont généralement pas compatibles avec ces dispositifs.

Ce dépôt propose une approche alternative basée sur l'utilisation de bandes de pléthysmographie thoraco-abdominale. Ces dernières permettent d'estimer le volume courant à partir des variations de volume du thorax et de l'abdomen, offrant ainsi un moyen non invasif de caractériser la mécanique respiratoire et de suivre l'évolution de la détresse respiratoire au cours du traitement.

En complément de l'estimation du volume courant, ces bandes permettent également de quantifier l'asynchronisme thoraco-abdominal, un marqueur de l'altération de la mécanique respiratoire, associé à la sévérité de la détresse respiratoire.

L'objectif est ainsi de proposer des outils permettant une évaluation quantitative, non invasive et reproductible de la fonction respiratoire, afin de faciliter le suivi des patients et la comparaison des différentes stratégies de prise en charge.

Ce projet contient :
- [les scripts permettant de calibrer les bandes de pléthysmographie dans le cadre de la détresse respiratoire](excel_tool/)
- [les scripts permettant de calculer l'angle de phase (Konno & Mead)](matlab_tools)


**Presentation de l'application**:

<img src="./img/animation1_bande_plethysmo.gif" width="50%" height="50%">

<img src="./img/animation2.gif" width="50%" height="50%">

# 1. Calibrations de bandes_plethysmographies pour l'estimation du volume courant
Calibrations de bandes de plethysmographies

Scripts pour la calibration de bandes de pléthysmographies.
Après acquisition des signaux; un script vba a été produit pour la segmentation de signaux respiratoires (detection de pics) pour la mesure du volume courant

## Bandes de pléthysmographies

![img0](img/bande_de_plethy.png)

**Necessite Microsoft Excel**

## Importer les données d’Acqknowledge à Excel :quelques recommandations …

- Appliquer des filtres passe bas de fréquence de coupure 1 Hz (FIR) pour les signaux du Thorax et de l’Abdomen

- Eliminer une éventuelle ligne de base en soustrayant les signaux à leurs moyennes

- Ré-échantillonner les données à une fréquence de 100 – 150 Hz pour pouvoir les sauver sur un fichier Excel

## Méthode de calibration des bandes de pléthysmographie: Régression Linéaire Multiple

eq. 𝑉_𝑇=𝛼×𝑇_𝑎𝑏𝑑+𝜏× 𝑇_𝑡ℎ𝑜+𝐶𝑠𝑡𝑒

1. Etape 1 : Détermination des variables 𝛼, 𝜏 et 𝐶𝑠𝑡𝑒 pour construire le modèle
2. Etape 2 : Utiliser le modèle pour calculer le volume courant prédit (𝑉_𝑇) au moyen de 𝑇_𝑎𝑏𝑑 et 𝑇_𝑡ℎ𝑜 uniquement. 


![img1](img/img1.jpg)

![img2](img/img2.jpg)

![img3](img/img3.jpg)

## Protocole

### 1. Calibration des bandes de pléthysmographies
![img4](img/img4.jpg)
### 2. Utilisation des bandes de pléthysmographies
![img5](img/img5.jpg)

## Résultats

Representation des signaux du thorax et de l'abdomen 

### Regression lineaire

![img4_linear_plan](img/img4_linear_plan.jpg)


### Comparaison avec un réseaux de neurones

![img_ann](img/img_bayesian.jpg)

![img_nn](img/img_neural_net.jpg)

### Résultats des prédictions

![img_res](img/prediction_res.jpg)

# 2. Calcul de l'angle de phase

Mesure du déphasage moyen entre les sisgnaux du thorax et de l'abdomen.
L'angle de phase est un indicateur de la qualité de la respiration.
Plus l'angle de déphasage est grand plus la détresse respiratoire est importante.

Cet angle de phase est calculé en mesurant les distances $m$ et $s$ representées sur la conique, où:
- $m$ est l’épaisseur de la conique à mi-hauteur
- $s$ l’épaisseur de la conique
- $\phi$ l'angle de phase

$$\phi=\left\lbrace{\pi - arcsin(\frac{m}{s}), \text{ if } \phi < 90 \text{ deg}\atop arcsin(\frac{m}{s})\text{ otherwise.}}\right.$$ 

Les signaux du thorax et de l'abdomen sont segmentés cycle par cycle au moyen d'une [détection des extrema par prééminance](https://fr.mathworks.com/help/signal/ref/findpeaks.html).

![img6](img/km-illustration.png)

Exemple de signaux obtenus et mesures associées:

![img7](img/km-plot1.tif)

![img8](img/km-plot2.png)
