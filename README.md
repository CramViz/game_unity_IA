# 🔴 Red vs Green Battle 🟢

### Jeu de stratégie et de combat automatisé développé sous Unity 6

## 📖 Présentation

**Red vs Green Battle** est un projet de simulation de combat en 3D développé avec **Unity 6 et C#**, mettant en scène deux armées de drones et de tourelles autonomes.

L'objectif est de concevoir un système d'intelligence artificielle capable de gérer les déplacements, la sélection des cibles, les attaques et la coordination des unités sur un champ de bataille.

Les deux armées s'affrontent automatiquement jusqu'à l'élimination d'un camp.

## 🎮 Fonctionnalités

- **Intelligence artificielle autonome** : chaque unité prend ses décisions grâce à des arbres de comportement (*Behavior Trees*).
- **Coordination stratégique** : répartition des drones rouges en deux escouades de 7 et 6 unités pour concentrer leurs attaques sur les tourelles ennemies.
- **Navigation intelligente** : déplacements autonomes avec Unity NavMesh et évitement des obstacles.
- **Système de combat** : drones équipés de missiles et tourelles défensives.
- **Explosions et dégâts de zone** : effets visuels et système de dégâts lors de la destruction des unités.
- **Gestion des armées** : suivi des unités, sélection des cibles prioritaires et réattribution des objectifs.
- **Interface dynamique** : affichage du nombre de drones, de tourelles et des points de vie restants.

## 🧠 Intelligence artificielle

L'IA repose sur une architecture combinant :

- **Behavior Designer** pour les arbres de comportement.
- **ArmyManager** pour la gestion des armées et le suivi des unités.
- **ArmyManagerRed** pour la coordination des escouades et la priorisation des cibles.
- **NavMeshAgent** pour la navigation et les déplacements.
- **Scripts C# personnalisés** pour les attaques, la gestion de la santé et les explosions.

Les drones peuvent identifier des cibles ennemies, se déplacer vers elles et engager automatiquement le combat.

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Unity 6 | Moteur de jeu 3D |
| C# | Programmation des mécaniques |
| Behavior Designer | Intelligence artificielle |
| Unity NavMesh | Navigation autonome |
| Unity Physics | Détection des collisions |
| TextMeshPro | Interface utilisateur |
| Particle Systems | Effets visuels et explosions |

## 🎯 Objectifs du projet

Ce projet permet d'explorer plusieurs problématiques liées à l'intelligence artificielle dans les jeux vidéo :

- Développer des agents autonomes.
- Implémenter des arbres de comportement.
- Coordonner plusieurs unités au sein d'une même équipe.
- Optimiser la sélection et la priorisation des cibles.
- Simuler des affrontements entre agents intelligents.

## 🚀 Perspectives d'amélioration

- Développement de stratégies adaptatives selon l'évolution du combat.
- Amélioration de la coopération entre drones et tourelles.
- Ajout de nouvelles unités et capacités.
- Optimisation des performances et de la navigation.
- Mise en place de statistiques avancées pour analyser les résultats des affrontements.

---

**Projet Unity — Intelligence artificielle, simulation multi-agents et programmation C#.**
