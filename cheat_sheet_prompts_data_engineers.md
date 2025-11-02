# Cheat Sheet : 50 Prompts Essentiels pour Data Engineers

## Prompts SQL d'Optimisation

### Requêtes complexes
1. "Génère une requête SQL optimisée pour analyser les cohortes d'utilisateurs par mois d'acquisition, avec calcul de LTV sur 12 mois, en gérant les valeurs nulles et en utilisant les index appropriés"

2. "Crée une requête SQL pour détecter les doublons dans une table de transactions basée sur email + timestamp + montant, avec stratégie de déduplication qui garde la transaction la plus récente"

3. "Écris une requête SQL pour calculer le churn mensuel par segment client, avec fenêtres glissantes de 3 mois et comparaison année précédente"

### Performance et optimisation
4. "Optimise cette requête SQL lente : [insérer requête] - ajoute des index suggérés, réécrit les jointures si nécessaire, et explique chaque optimisation"

5. "Génère une requête SQL qui utilise des CTE (Common Table Expressions) pour calculer des métriques complexes en plusieurs étapes, avec documentation de chaque étape"

6. "Crée une requête SQL avec partitionnement pour traiter efficacement de grands datasets temporels, avec exemples pour PostgreSQL et Snowflake"

## Prompts de Génération de Pipelines

### Airflow
7. "Crée un DAG Airflow pour synchroniser quotidiennement les données clients depuis Salesforce vers Snowflake, avec validation des schémas, notifications en cas d'échec, et retry exponentiel"

8. "Génère un DAG Airflow pour le traitement par lots de fichiers CSV avec parallélisation dynamique, monitoring des ressources, et nettoyage automatique des fichiers temporaires"

9. "Crée un template de DAG Airflow avec bonnes pratiques : logging structuré, gestion des secrets, tests unitaires, et documentation automatique"

### dbt
10. "Génère un modèle dbt pour transformer les événements bruts en table analytique de sessions utilisateurs, avec tests de qualité et documentation automatique"

11. "Crée une macro dbt personnalisée pour gérer les changements de schéma (SCD Type 2) avec historisation complète et performance optimisée"

12. "Structure un projet dbt complet avec modèles intermédiaires, modèles finaux, tests, et documentation pour une plateforme e-commerce"

### Prefect
13. "Crée un flow Prefect pour l'ingestion de données en temps réel avec traitement par micro-batches, gestion des backpressure, et monitoring des performances"

14. "Génère un workflow Prefect avec orchestration conditionnelle basée sur la qualité des données, avec alertes et récupération automatique"

## Prompts Python/PySpark

### Transformation de données
15. "Crée un script PySpark pour nettoyer un dataset de ventes avec déduplication, gestion des valeurs aberrantes, et agrégation par catégorie produit"

16. "Génère un script Python pour valider la qualité des données avec profiling automatique, détection d'anomalies, et rapport détaillé"

17. "Écris un script PySpark pour joindre plusieurs datasets volumineux avec stratégie de broadcast optimisée et gestion de la mémoire"

### Tests et validation
18. "Génère des tests unitaires complets pour une fonction de transformation de données Python avec pytest, fixtures, et couverture de code"

19. "Crée un framework de test de pipelines de données avec validation de schéma, tests d'intégrité, et comparaison avant/après"

20. "Écris des tests de performance pour des jobs Spark avec benchmarking, profiling, et identification des goulots d'étranglement"

## Prompts de Documentation Technique

### Documentation de code
21. "Analyse ce script Python complexe et génère une documentation technique complète avec : description fonctionnelle, explication des algorithmes clés, dépendances, et exemples d'utilisation"

22. "Crée une documentation API pour un endpoint de données avec schéma JSON, exemples de requêtes/réponses, gestion des erreurs, et cas d'usage"

23. "Génère une documentation d'architecture pour un système de traitement de données avec diagrammes, flux d'information, et décisions techniques"

### Contrats de données
24. "Crée un contrat de données pour une API d'authentification avec schéma JSON, exemples de requêtes/réponses, et gestion des codes d'erreur"

25. "Génère une spécification de données pour l'intégration entre systèmes avec validation de format, contraintes métier, et processus de réconciliation"

26. "Crée un dictionnaire de données complet pour un entrepôt de données avec définitions, types, relations, et règles de gouvernance"

## Prompts de Monitoring et Observabilité

### Alertes et surveillance
27. "Configure un système de monitoring pour pipelines de données avec métriques clés, alertes intelligentes, et tableaux de bord"

28. "Crée un framework de logging structuré pour les jobs de traitement avec niveaux de sévérité, contexte d'exécution, et agrégation automatique"

29. "Génère des règles d'alerte basées sur les anomalies de données avec détection automatique, seuils dynamiques, et escalades"

### Débogage et résolution d'incidents
30. "Crée un playbook de résolution d'incidents pour les échecs de pipelines avec diagnostic automatique, étapes de récupération, et post-mortem"

31. "Génère un outil de débogage pour jobs Spark avec analyse des logs, identification des erreurs courantes, et suggestions de correction"

## Prompts d'Architecture et Design

### Conception de systèmes
32. "Conçois une architecture de données pour une startup en croissance avec ingestion, stockage, traitement, et analyse, en justifiant chaque choix technologique"

33. "Crée un design pattern pour la gestion des données en temps réel avec streaming, batch, et serveless, en optimisant les coûts et la performance"

34. "Génère une stratégie de migration de données legacy vers le cloud avec plan de transition, validation, et rollback"

### Optimisation et scaling
35. "Optimise cette architecture de données pour réduire les coûts de 40% tout en maintenant les performances, avec alternatives technologiques"

36. "Crée une stratégie de scaling horizontal pour un pipeline de traitement avec partitionnement, parallélisation, et gestion des ressources"

## Prompts de Gouvernance et Sécurité

### Gestion de la qualité
37. "Implémente un framework de qualité de données avec profiling, validation, nettoyage, et monitoring continu"

38. "Crée des règles de gouvernance de données avec classification, PII detection, et politiques d'accès basées sur les rôles"

### Sécurité et conformité
39. "Génère une stratégie de sécurité pour un lac de données avec chiffrement, masquage, audit trails, et conformité RGPD"

40. "Crée un processus de validation de conformité pour les pipelines de données avec documentation automatique et rapports d'audit"

## Prompts d'Intégration et Déploiement

### CI/CD pour Data
41. "Configure un pipeline CI/CD pour projets de données avec tests automatisés, validation de schéma, et déploiement progressif"

42. "Crée un workflow d'intégration continue pour modèles dbt avec tests, documentation, et déploiement multi-environnements"

### Infrastructure as Code
43. "Génère des configurations Terraform pour une infrastructure de données complète avec réseaux, stockage, et compute, en suivant les meilleures pratiques"

44. "Crée des templates CloudFormation pour déployer un environnement de données serverless avec gestion des coûts et monitoring"

## Prompts Avancés et Spécialisés

### Machine Learning Ops
45. "Crée un pipeline MLOps complet avec entraînement, validation, déploiement, et monitoring de modèles, en intégrant la gestion des données"

46. "Génère un système de feature engineering avec versionnement, validation, et serving pour les modèles de machine learning"

### Streaming et Temps Réel
47. "Conçois une architecture streaming avec Kafka, Flink, et stockage pour l'analyse en temps réel, avec gestion des backpressure"

48. "Crée une solution de capture de données change (CDC) avec déduplication, ordering garanti, et récupération après incident"

### Optimisation des Coûts
49. "Analyse cette architecture de données et propose des optimisations de coûts avec alternatives serverless, spot instances, et stratégies de compression"

50. "Crée un framework de monitoring des coûts pour les ressources de données avec allocation par projet, alertes budgétaires, et recommandations d'optimisation"

## Bonnes Pratiques d'Utilisation

### Structure efficace des prompts
- Soyez spécifique sur le contexte et les contraintes
- Incluez des exemples de données ou de structure attendue
- Précisez les technologies et versions cibles
- Demandez des explications pour les choix techniques

### Itération et raffinement
- Commencez avec des prompts simples, puis ajoutez de la complexité
- Utilisez les résultats précédents comme contexte pour les itérations suivantes
- Validez toujours les générations avec des tests

### Validation humaine
- Ne faites pas confiance aveuglément aux générations
- Comprenez le code généré avant de le déployer
- Adaptez les générations à votre contexte spécifique