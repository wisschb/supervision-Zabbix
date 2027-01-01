# supervision-Zabbix
Projet de supervision réseau avec Zabbix : serveur Ubuntu (MariaDB, Apache, PHP) sur un ASUS, agent Zabbix 2 sur une VM Debian, interface web et guide d’installation

- Objectifs

. Installer un serveur sous Linux et l'administrer à distance en SSH
. Installer un agent sur un client et le relier au serveur
. Lire les mesures et les alertes dans l'interface web
. Apprendre à diagnostiquer des pannes

- Architecture
Machine : ASUS P5KL-AM, 4 Go de RAM
Système : Ubuntu Server
Rôle : Serveur Zabbix
Adresse IP du serveur Zabbix : 192.168.1.148
Adresse IP du Client Debian :  192.168.1.109

Les deux machines sont sur le même réseau. La VM est en mode pont (bridge).

- Composant
 
Zabbix server : Collecte les mesures et déclenche les alertes
Zabbix agent 2 : Relève les mesures sur la machine surveillée
MariaDB : Enregistre la configuration et l'historique
Apache et PHP : Affichent l'interface web
Ports utilisés : 10050 (le serveur interroge l'agent), 10051 (l'agent envoie au serveur), 80 (interface web).

- Réalisation
  1). Le serveur
  
1) Ajout du dépôt officiel Zabbix 7.0.
2) Installation de MariaDB, du serveur Zabbix, de l'interface web et de l'agent.
3) Création de la base de données zabbix et de son utilisateur, puis import des tables.
4) Ajout du mot de passe de la base dans zabbix_server.conf.
5) Démarrage des services.
6) Configuration de l'interface web sur http://192.168.1.148/zabbix.

  2). Le client
     
1) Installation du paquet zabbix-agent2
2) Réglage de Server, ServerActive et Hostname dans zabbix_agent2.conf
3) Redémarrage de l'agent
4) Ajout de la machine dans Zabbix avec le modèle Linux by Zabbix agent

Suite du projet : 

- Créer un tableau de bord
- Suivre la bande passante du réseau
- Provoquer une panne et vérifier l'alerte
- Ajouter un client Windows 10
- Ajouter le Raspberry Pi 4
