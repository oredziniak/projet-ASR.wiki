Vous êtes administrateur systèmes et réseaux junior depuis quelques mois dans une entreprise bancaire, OpenBank, et faites partie de l’équipe du département Informatique.

Logo bleu représentant 5 i accolés situés à gauche du titre Open Bank en noir
Logo d'Open Bank
OpenBank, située à Paris, est spécialisée dans les prêts immobiliers en ligne, et vient d'acquérir de nouveaux locaux situés à Nantes. La nouvelle équipe, fraîchement recrutée, intégrera donc les locaux de Nantes. 

Votre mission consistera donc à relier informatiquement le site de Paris au site de Nantes. 

Pour lancer le projet, votre responsable, Sigfried Hermann,  DSI, s’adresse à vous dans le cadre de la réunion technique pour vous expliquer l'objectif général de la mission. Pour être sûr de ne rien oublier, vous avez enregistré ses [consignes](https://i.vimeocdn.com/video/1173148194-d80bee312cfece58a816c108582ac99f6ce2fbd5322eaa711c3ac2cc7db6bdaa-d?mw=900&mh=509) afin de vous y référer plus tard:



 

 Le soir même, vous recevez un mail de cadrage de Sigfried : 

 

De : Sigfried Hermann 
À : Moi
Objet : Détails mission mise en place ADDS-RODC-VPN

Re,

Comme discuté en réunion, il faut maintenant que tu commences la configuration du serveur Windows 2019 avec le service ADDS dans les locaux de Paris, avec tous les employés de l’entreprise. 

Lorsque tu auras lu [l](https://docs.google.com/document/d/1pXZUxXC5xKwlkseXSnA6JTi-9wZ_7VuwN2FIvdBjz7A/edit?usp=sharing)[e cahier des charges ](https://s3-eu-west-1.amazonaws.com/course.oc-static.com/projects/ASR_P6_Gerez_postes_travail_entreprise/Cahier_des_charges+.pdf)de l’annuaire Open Bank, je t’encourage fortement à tester ton installation via [VirtualBox ](https://s3-eu-west-1.amazonaws.com/course.oc-static.com/projects/ASR_P6_Gerez_postes_travail_entreprise/Procedure_VirtualBox.pdf)afin de réaliser une maquette avant de te lancer dans la production. 

Voici quelques éléments à garder en tête pour mener à bien le projet :

Pense à installer le serveur RODC (toujours sous Windows serveur 2019) dans les locaux de Nantes. 
Et bien sûr à faire le lien entre les deux sites en installant les serveurs qui serviront de VPN. Deux serveurs (Linux ou pfSense), je te laisse voir ça.
N’oublie pas de bien séparer les deux sites actuellement existants (Paris et Nantes), et de créer les partages réseaux et les GPO mentionnés dans le cahier des charges. 
Toutes nos stations de travail sont en Windows 10, fais donc tes tests avec une machine Windows 10 branchée sur le serveur RODC. 
Configure le VPN entre les deux sites afin d’ajouter et de synchroniser le RODC. 
Ça représente beaucoup d’informations, mais tu devrais avoir tous les éléments dont tu as besoin. 

Avant de passer les éléments en production, j'aimerais pouvoir vérifier les configurations mais je n'aurai pas accès à mon ordinateur... Peux-tu prévoir de m'envoyer des captures d'écran de ton installation de Windows serveur 2019 ? Et pour finir, pourras-tu également m’envoyer le fichier de configuration du VPN ?

Tiens-moi au courant si besoin.

Bonne soirée,

Sigfried

Ça y est, vous êtes prêt à démarrer votre mission. C'est parti !

Livrables
Une copie d’écran de la page “À propos de votre PC “ Windows 2019, prouvant son installation, au format PNG.
Une copie d’écran de la page Utilisateurs et Ordinateurs de l’AD principal, montrant les différents services créés et les utilisateurs présents, au format PNG.
Une copie d’écran de l’onglet “Propriété” du répertoire SharedCompanyDocs, montrant les différents répertoires et leurs droits, au format PNG.
Une copie d’écran des différentes GPO au format PNG.
Les fichiers de configuration du VPN dans une archive .zip.