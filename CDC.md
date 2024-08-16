# Cahier des charges projets 1 : société de comptabilité

## Présentation du contexte de la problématique

### 1.1 Client
	**Nom**: Mr.Bob
	**profession**: gestionnaire de l’informatique dans une boite de comptabilité

### 1.2 Métier et besoin
	Mr. Bob est gestionnaire en informatique et désire un script de monitoring, surveillance qui lui permettrait de savoir quand est ce que ses clients lui donnent des factures.

## 2Partie prenante au projet

### 2.1 Client
	-Mr. Bob
### 2.2 Prestataires
	-Ladrière Guillaume


## 3. Objectif/justification du projet
	Mr Bob cherche un moyen dynamique de savoir quand il recevra de nouvelles factures. 

## 4. Profil des utilisateurs

Comptable, il cherche une interface facile, rediriger les informations dans un csv

## 5. Fonctionnalités détaillées

**5.1 Interface en ligne de commande (CLI)**

Description : Le script doit fournir une interface en ligne de commande permettant à l'utilisateur de configurer et d'exécuter l'application.
Détails :
Utiliser la librairie argparse pour gérer les options et les arguments.
Les options incluent :
Répertoire à surveiller : Chemin du répertoire à surveiller.
Mode de stockage des métadonnées : Choix entre CSV ou SQLite.
Fichier de log : Chemin du fichier où les logs seront enregistrés.
Actions supplémentaires : Définir des actions spécifiques à exécuter lors d'événements.
Fournir un message d'aide complet expliquant l'utilisation de chaque option.
2. Interaction en mode "Shell"
Description : Le script doit inclure une interface interactive de type shell pour permettre des interactions dynamiques avec l'utilisateur.
Détails :
Utiliser la librairie cmd pour implémenter un shell interactif.
Permettre à l'utilisateur de :
Afficher les fichiers surveillés : Lister les fichiers avec leurs métadonnées.
Mettre à jour les paramètres : Modifier les options de surveillance en temps réel.
Afficher les logs : Afficher les derniers événements détectés.
Forcer une vérification : Exécuter une vérification manuelle du répertoire surveillé.
3. Récupération des métadonnées des fichiers
Description : Le script doit parcourir un répertoire spécifié et extraire les métadonnées des fichiers présents.
Détails :
Extraire les informations suivantes pour chaque fichier :
Nom du fichier
Date de création
Date de dernière modification
Taille du fichier
Stocker ces métadonnées dans un fichier CSV ou une base de données SQLite selon l'option choisie.
4. Surveillance du répertoire en temps réel
Description : Le script doit surveiller en temps réel le répertoire spécifié pour détecter les événements de création, modification, et suppression de fichiers.
Détails :
Utiliser la librairie watchdog pour surveiller le répertoire.
Détecter les événements suivants :
Création de fichier : Un nouveau fichier a été ajouté au répertoire.
Modification de fichier : Un fichier existant a été modifié.
Suppression de fichier : Un fichier a été supprimé du répertoire.
5. Mise à jour des métadonnées et logging
Description : Le script doit mettre à jour les métadonnées et enregistrer les événements détectés.
Détails :
À chaque événement détecté :
Mise à jour des métadonnées : Modifier ou supprimer les informations dans le fichier CSV ou la base de données SQLite.
Log des événements : Enregistrer l'événement (type d'événement, nom du fichier, date et heure, etc.) dans un fichier de log.
6. Actions spécifiques en fonction des événements [Bonus]
Description : Le script doit pouvoir exécuter des actions spécifiques en réponse à certains événements.
Détails :
Permettre la configuration des actions suivantes :
Notification : Envoyer une notification par email ou autre méthode lorsqu'un événement est détecté.
Sauvegarde automatique : Copier un fichier vers un répertoire de sauvegarde lors de sa création ou modification.
Suppression automatique : Supprimer un fichier automatiquement après sa création.
Configurer ces actions via des options en ligne de commande ou des commandes dans le mode shell interactif.

Exigences non fonctionnelles
-Actions spécifique en fonction des événements
Contraintes
-Language : python 3
-Bibliothèque : 
	-argparse pour la gestion des options en ligne de commande
	-cmd pour un interface interactive en shell
	-watchdog pour une surveillance en temps réel du répertoire
	-csv pour une gestion des fichiers.
-Gestion d’erreur: le script doit gérer les erreurs à l’aide du try except
Budget et coût
	-Estimation coûts:
- 1 programmeurs junior pendant une semaine = 1200 euros
- logiciel et matériel : 100 euros
-imprévus : 10% (120 euros)
	-Coûts totaux estimés à 1420 €
