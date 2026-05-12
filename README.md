# Lab21 - Sensor Explorer & Activity Tracker

Une application Android exhaustive pour explorer, visualiser et analyser les données des capteurs de l'appareil en temps réel.

## 🚀 Fonctionnalités

- **Liste des Capteurs** : Inventaire technique complet de tous les capteurs présents sur le dispositif (nom, version, consommation, portée, etc.).
- **Visualisation Graphique** : Graphiques en temps réel pour les capteurs environnementaux (Température, Humidité, Proximité) et le champ magnétique.
- **Suivi de Mouvement** : Analyse de l'Accéléromètre, du Gyroscope et de la Gravité avec calcul de la norme.
- **Compteur de Pas** : Utilisation du capteur matériel de pas (`STEP_COUNTER`) avec gestion dynamique des permissions sur Android 10+.
- **Boussole** : Fusion de données entre l'accéléromètre et le magnétomètre pour une orientation précise.
- **Reconnaissance d'Activité** : Algorithme de classification de mouvements (Repos, Marche, Saut) basé sur un filtre passe-bas et l'analyse de la variance.

## 🛠 Détails Techniques & Optimisations

### Performance et Qualité du Code
- **Zéro Allocation en Routine de Rendu** : Optimisation de `LineChartView` pour éviter la création d'objets `Path` ou `StringBuilder` dans `onDraw()`.
- **Gestion Efficace des Capteurs** : Utilisation de `StringBuilder` pré-alloués dans `onSensorChanged` pour minimiser la pression sur le Garbage Collector (GC).
- **Architecture Moderne** :
    - Migration vers `OnBackPressedDispatcher` pour la gestion du bouton retour.
    - Utilisation de `ActivityResultLauncher` pour les demandes de permissions.
    - Pattern Navigation Drawer pour une navigation fluide entre les modules.

### Algorithmes
- **Filtre Passe-Bas** : Implémenté dans la reconnaissance d'activité pour isoler l'accélération linéaire de la gravité.
- **Simulation** : Système de simulation intégré pour les capteurs environnementaux manquants (utile pour les tests sur émulateur).

## 📱 Configuration Requise

- **Version Android** : API 29 (Android 10) ou supérieure recommandée (pour le support complet de `ACTIVITY_RECOGNITION`).
- **Permissions** : 
    - `android.permission.ACTIVITY_RECOGNITION`

## 🏗 Installation

1. Clonez le dépôt.
2. Ouvrez le projet dans **Android Studio**.
3. Synchronisez les fichiers Gradle.
4. Déployez sur un appareil physique pour une expérience optimale des capteurs.
