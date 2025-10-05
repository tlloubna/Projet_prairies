# Analyse des trajectoires de biodiversité des prairies 🌱  
*Projet ZZ2 - F4 (ISIMA / INRAE UREP)*  

**Auteurs :** Loubna Taleb, Zélie Besancenet  
**Encadrants :** Franck Jabot (tuteur entreprise), Jonas Koko (référent académique)  
**Date :** Mars 2024  
**Durée du projet :** 60h  

---

##  Contexte
Les prairies jouent un rôle écologique et agronomique majeur :  
- Elles constituent un **puits de carbone** important.  
- Elles offrent un **habitat riche en biodiversité**.  
- Elles participent à la **prévention de l’érosion** et au maintien des sols.  

Ce projet, mené en collaboration avec l’**INRAE (Unité Prairial – UREP)**, s’appuie sur des données issues de la littérature scientifique (Wilfahrt et al., *Journal of Ecology*, 2023).  
L’objectif est d’analyser la **dynamique de décroissance des espèces prairiales** sur 15 ans, en fonction de leur abondance initiale et de la fertilisation.

---

##  Objectifs
1. **Tester l’influence de l’abondance initiale** :  
   Les espèces initialement abondantes décroissent-elles différemment des espèces moins abondantes ?  

2. **Évaluer l’effet de la fertilisation** :  
   La fertilisation (NPK) modifie-t-elle significativement la trajectoire de décroissance des espèces prairiales ?  

---

##  Méthodologie
Deux approches complémentaires ont été utilisées :  

### 1. Méthode par matrices de distance  
- Calcul de la **distance euclidienne** entre trajectoires d’abondance.  
- Construction de matrices de **différence d’abondance initiale**.  
- Corrélation entre les deux matrices pour identifier les liens entre abondance initiale et décroissance.  

### 2. Méthode statistique (ANOVA)  
- Application de l’**analyse de variance (ANOVA)** pour tester :  
  - l’effet de l’abondance initiale,  
  - l’effet de la fertilisation.  
- Interprétation des résultats via les **p-values** (seuil α = 0.05).  

---

##  Résultats principaux
- **Abondance initiale** :  
  Les espèces initialement abondantes décroissent plus lentement que les espèces rares.  
- **Fertilisation (NPK)** :  
  La fertilisation accélère la décroissance de certaines espèces dominantes.  
- **Corrélations** :  
  Des corrélations élevées (>0.7) indiquent des trajectoires très différentes selon les conditions initiales et les traitements.  

---

##  Perspectives
- Étendre l’analyse à d’autres facteurs environnementaux (climat, pâturage).  
- Intégrer des modèles prédictifs de dynamique de biodiversité.  
- Développer des visualisations interactives (R Shiny, Python Dash).  

---

##  Outils et technologies
- **R** (tidyverse, ggplot2, stats)  
- **Markdown / LaTeX** pour la documentation  
- **GitHub** pour la gestion de version et la diffusion  

