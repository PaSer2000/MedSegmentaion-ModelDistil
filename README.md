# ModelDistil - Medical Classification & Segmentation

Ce projet explore différentes stratégies de Distillation de Connaissances (Knowledge Distillation) appliquées à la classification d'images médicales. L'objectif est de transférer l'expertise d'un modèle "Maître" (complexe et lourd) vers un modèle "Élève" (léger et rapide), tout en préservant des performances élevées pour le diagnostic médical.

Le diagnostic assisté par ordinateur pour la détection de maladies et tumeurs nécessite souvent des modèles profonds gourmands en ressources. Ce répertoire propose une étude comparative de plusieurs méthodes de distillation pour permettre le déploiement de modèles efficaces sur des dispositifs aux capacités limitées (mobiles, terminaux hospitaliers), sans sacrifier la précision.

Le projet compare quatre méthodes de distillation :

- Distillation par Logits (Response-based) : L'élève apprend à reproduire la distribution de probabilités finale du maître pour capturer les nuances entre les classes.

- Distillation par Features (Feature-based) : On aligne les cartes de caractéristiques internes pour que l'élève adopte la même "vision" des textures tumorales.

- Distillation par Attention (Attention-based) : L'élève apprend à focaliser ses poids sur les mêmes zones critiques de l'image (les régions tumorales) que le maître.

- Distillation Relationnelle (Relational RKD) : Au lieu d'étudier les images seules, l'élève apprend à modéliser les relations de similarité entre les différents patients d'un même groupe.
