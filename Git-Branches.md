# Typologie des branches

Les branches sont nommées selon la convention suivante

* **/master**

    C'est la branche principale, qui représente la version *edge* du projet. C'est dans cette branche que sont intégrées les fonctionnalités (*/feature-xxx*) une fois terminées.

    **Ne jamais coder directement sur master**

* **/FEATURE-xxx**

    Ces branches sont les branches de travail : chaque fonctionnalité est développée dans une branche dédiée, clonée de /master en début de travail.

    Cette branche est amenée à être revue + mergée via un *pull request* dès que la fonctionnalité est prête à être mise en production.

* **/REFACTOR-xxx**

    Ces branches sont des branches de travail de restructurations du code.

* **/FIX-xxx**

    Ces branches sont des branches de travail de corrections de bug.

* **/HOTFIX-xxx**

    Ces branches sont des branches de travail de correction de bug urgentes ou faisant suite à un FIX-xxx incorrect.