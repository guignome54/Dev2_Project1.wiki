# Cahier des Charges : Script de Monitoring pour Société de Comptabilité

## 1. Présentation du Contexte de la Problématique

### 1.1 Client

- **Nom**: Mr. Bob
- **Profession**: Gestionnaire de l’informatique dans une société de comptabilité

### 1.2 Métier et Besoin

Mr. Bob est gestionnaire en informatique et désire un script de monitoring et de surveillance qui lui permettrait de savoir quand ses clients transmettent des factures.

## 2. Parties Prenantes au Projet

### 2.1 Client

- Mr. Bob

### 2.2 Prestataire

- Ladrière Guillaume

## 3. Objectif/Justification du Projet

Mr. Bob cherche un moyen dynamique d’être averti quand ses clients ont ajouté ou modifié un document dans le système de fichiers.

## 4. Profil des Utilisateurs

- **Gestionnaire et employés** : Ils demandent une interface facile à utiliser, avec redirection des informations vers un fichier CSV.

## 5. Fonctionnalités Détaillées

### 5.1 Interface en Ligne de Commande (CLI)

- **Détails** :
  - Répertoire à surveiller : Chemin du répertoire à surveiller.
  - Mode de stockage des métadonnées : Choix entre CSV ou SQLite.
  - Fichier de log : Chemin du fichier où les logs seront enregistrés.
  - Actions supplémentaires : Définir des actions spécifiques à exécuter lors d'événements.
  - Fournir un message d'aide complet expliquant l'utilisation de chaque option.

### 5.2 Interaction en Mode "Shell"

- **Détails** :
  - Permettre à l'utilisateur de :
    - Afficher les fichiers surveillés : Lister les fichiers avec leurs métadonnées.
    - Mettre à jour les paramètres : Modifier les options de surveillance en temps réel.
    - Afficher les logs : Afficher les derniers événements détectés.

### 5.3 Récupération des Métadonnées des Fichiers

- **Détails** :
  - Extraire les informations suivantes pour chaque fichier :
    - Nom du fichier
    - Date de création
    - Date de dernière modification
    - Taille du fichier
  - Stocker ces métadonnées dans un fichier CSV ou une base de données SQLite selon l'option choisie.

### 5.4 Surveillance du Répertoire en Temps Réel

- **Détails** :
  - Détecter les événements suivants :
    - Création de fichier : Un nouveau fichier a été ajouté au répertoire.
    - Modification de fichier : Un fichier existant a été modifié.
    - Suppression de fichier : Un fichier a été supprimé du répertoire.

### 5.5 Mise à Jour des Métadonnées et Logging

- **Description** : Le script doit mettre à jour les métadonnées et enregistrer les événements détectés.
- **Détails** :
  - À chaque événement détecté :
    - Mise à jour des métadonnées : Modifier ou supprimer les informations dans le fichier CSV ou la base de données SQLite.
    - Log des événements : Enregistrer l'événement (type d'événement, nom du fichier, date et heure, etc.) dans un fichier de log.

### 5.6 Actions Spécifiques en Fonction des Événements

- **Description** : Le script doit pouvoir exécuter des actions spécifiques en réponse à certains événements.
- **Détails** :
  - Permettre la configuration des actions suivantes :
    - Notification : Envoyer une notification par email ou autre méthode lorsqu'un événement est détecté.
    - Sauvegarde automatique : Copier un fichier vers un répertoire de sauvegarde lors de sa création ou modification.
    - Suppression automatique : Supprimer un fichier automatiquement après sa création.
  - Configurer ces actions via des options en ligne de commande ou des commandes dans le mode shell interactif.

## 6. Exigences Non Fonctionnelles

- **Actions spécifiques en fonction des événements**.

## 7. Contraintes

- **Langage** : Python 3
- **Bibliothèques** :
  - `argparse` pour la gestion des options en ligne de commande
  - `cmd` pour une interface interactive en shell
  - `watchdog` pour une surveillance en temps réel du répertoire
  - `csv` pour la gestion des fichiers CSV
- **Gestion d’erreur** : Le script doit gérer les erreurs à l’aide de `try except`.

## 8. Budget et Coût

### Estimation des Coûts

- **Ressources Humaines** :
  - 1 programmeur junior pendant une semaine = 1200 euros
- **Logiciels et Matériels** : 100 euros
- **Imprévus (10%)** : 120 euros

### Coût Total Estimé

- **Coût Total Estimé du Projet** : 1420 euros
