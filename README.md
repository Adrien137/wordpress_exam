WordPress Exam – Déploiement automatisé avec Ansible
Description

Ce projet permet de déployer automatiquement une instance WordPress avec :
Apache
PHP
MariaDB

Configuration automatique de la base de données
Configuration automatique de wp-config.php
Activation du module rewrite
VirtualHost Apache configuré
Le tout via Ansible et des rôles Ansible Galaxy.
Architecture

Le déploiement installe :

Serveur Web : Apache2

Base de données : MariaDB

Application : WordPress

OS cible : Debian/Ubuntu
