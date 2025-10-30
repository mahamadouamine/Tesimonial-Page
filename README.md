# Témoignages Codeloccol

Ce projet est une page web présentant les témoignages d’étudiants de Codeloccol.
Elle a été réalisée entièrement en HTML et CSS, avec une attention particulière portée à la mise en page, aux couleurs et à la compatibilité sur tous les écrans.

## Objectif du projet

L’objectif principal est de mettre en avant les retours d’expérience des apprenants de Codeloccol d’une manière visuellement attrayante.
Chaque carte de témoignage met en lumière un étudiant, son rôle et son message personnel.
Tout en montrant une touche propre à l’identité de Codeloccol.

## Structure du projet

La page est divisée en plusieurs sections horizontales, chacune contenant une ou plusieurs cartes de témoignages.
Ces cartes sont construites avec :

une photo circulaire du profil ;
le nom et le rôle de la personne ;
un texte de témoignage clair et bien espacé ;
une évaluation visuelle avec des étoiles.

Le haut de la page présente un en-tête avec le titre principal et une courte description du but de la page.

## Design et style

Le style visuel est un point fort du projet.
Le fond de la page utilise un dégradé linéaire en diagonal (°), pour créer une ambiance dynamique.
Chaque carte possède une bordure multicolore créée grâce à la propriété :

css
background: linear-gradient(white, white) padding-box,
            linear-gradient(135deg, #ff6b6b, #45b7d1, #f9ca24, #26de81) border-box;

Cette technique permet d’obtenir un effet de bordure en dégradé sans altérer le fond blanc à l’intérieur.
Les coins sont adoucis avec border-radius, ce qui donne un rendu élégant et harmonieux.

## Responsive Design

Le projet est totalement responsive.
Grâce à Flexbox et aux media queries, les cartes se réorganisent automatiquement selon la taille de l’écran :

sur les grands écrans, elles s’affichent côte à côte ;
sur mobile, elles se placent en colonne pour une lecture plus fluide.

---

## Résumé

Ce projet démontre la compréhension des principes du HTML, du CSS (flex, dégradés, bordures personnalisées) et du design adaptatif.
Il illustre parfaitement la capacité à créer une page web, claire et agréable à naviguer, tout en reflétant la communauté dynamique de Codeloccol.



![Desktop](images/Desktop.png)
![Responsive](images/Responsive.png)
