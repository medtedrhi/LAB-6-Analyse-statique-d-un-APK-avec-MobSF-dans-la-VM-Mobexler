# LAB-6-Analyse-statique-d-un-APK-avec-MobSF-dans-la-VM-Mobexler


1-Informations Générales

Application : app-release.apk

Analyste : Simo

Date : 18 Mars 2026

Hash SHA-256 : fac61745dc9903786fb9ede62a962b399f7348f0bb6f099b332667591033b9c

Outil utilisé : MobSF (Mobile Security Framework) v4.0

2-Résumé Exécutif

L'analyse statique de l'application révèle un niveau de risque moyen à élevé. Bien que l'application soit correctement signée (v2), elle demande plusieurs permissions dangereuses liées au stockage et expose un Receiver, ce qui pourrait permettre une communication inter-processus non autorisée.

3-Top 3 Vulnérabilités Identifiées

Vulnérabilité 1 : Permissions Excessives (Dangerous Permissions)
Sévérité : Élevée

Preuve : Tes captures 3 et 4 montrent READ_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE et READ_MEDIA_IMAGES marqués en rouge (dangerous).

Description : L'application peut lire et modifier tous les fichiers de l'utilisateur. Si l'application n'est pas une galerie ou un gestionnaire de fichiers, cela viole le principe du moindre privilège.

<img width="1403" height="364" alt="image" src="https://github.com/user-attachments/assets/74d0220e-44bb-4542-9303-3bfe77fddf1a" />

Vulnérabilité 2 : Composant Exporté sans Protection
Sévérité : Moyenne

Preuve : Ta 1ère capture indique 1 Exported Receiver.

Description : Un "Receiver" exporté est accessible par n'importe quelle autre application sur le téléphone. Cela peut être utilisé pour injecter des données malveillantes ou déclencher des actions internes.

<img width="1413" height="128" alt="image" src="https://github.com/user-attachments/assets/72744a41-b446-401e-ab33-447853d683e6" />

Vulnérabilité 3 : Utilisation d'API de Cryptographie et Réseau
Sévérité : À vérifier (Moyenne)

Preuve : Ta dernière capture montre l'usage de Crypto et TCP Socket.

Description : La présence de sockets TCP et de fonctions Crypto sans configuration de sécurité réseau (network_security_config.xml) peut exposer les données à des attaques de type Man-In-The-Middle (MITM).

<img width="1653" height="951" alt="image" src="https://github.com/user-attachments/assets/fd87eab0-4f29-4e93-a7b2-8e914dcd966f" />

