Scénario
L'entreprise Rainbow Bank est une banque internationale, située à Paris, qui propose des services financiers innovants pour ses nombreux clients particuliers.

Logo de Rainbow Bank
Logo de Rainbow Bank
Vous êtes administrateur systèmes et réseaux au sein du “Pôle Systèmes et Réseaux”, sous la responsabilité d’Aurélie Fernandez. Ce pôle fait lui-même partie de la DIL (direction Infrastructure et Logistique) pilotée par Catherine Jettamie, et composée de 70 personnes. 

Ce matin en arrivant au bureau, vous voyez ce message plein d’enthousiasme d’Aurélie :

 

Aurélie : “Bonjour ! J’ai une super nouvelle. Catherine est absolument ravie de notre dernier projet, encore bravo à toi. Du coup, elle est en confiance et a décidé de débloquer le budget pour le projet EXTRANET. Elle nous a chargés de monter un prototype opérationnel pour valider l’infrastructure qu’on lui a proposée. Si tout se passe bien, nous pourrons contractualiser ensuite avec le prestataire pour le développement. 

Tu verras, je t’ai laissé un mail qui récapitule la procédure à suivre. À bientôt !“

 

Ça vous motive dès le matin ! Vous ouvrez donc votre boîte mail :

 

Objet : Projet EXTRANET : brief prototype
De : Aurélie Fernandez
À : Moi

Hello,

Catherine a validé le périmètre que nous avons proposé pour le projet EXTRANET. Voici mon brief pour que tu démarres ton travail sur ce projet.

Dans un premier temps, tu vas créer un prototype du serveur qui va héberger les sites. Tu trouveras en pièce jointe le compte rendu de notre réunion de la semaine dernière. Il y a toutes les étapes à suivre dont on avait parlé, et que j’ai étoffées pour te guider sur ce prototype.

Je te mets également en pièces jointes les maquettes des arborescences de fichiers des deux vhosts. Pour tester tout ça, tu peux te servir de ton poste de travail, il faudra que tu jongles avec la configuration réseau (tu peux aussi utiliser une seconde VM pour simuler les deux infrastructures réseaux). Attention à ne pas te bannir toi-même :) !

Quelques petits détails concernant les technologies à utiliser, et dont j’aurai besoin qu’on rediscute ensemble pendant notre débriefing :

Catherine a relevé que NGINX faisait aussi une bonne percée sur le marché des services web. J’aimerais donc que tu fasses une comparaison avec Apache en mettant en place le service web avec NGINX également. Comme ça on pourra discuter des différences que tu auras pu identifier.
Je n’ai pas encore bien compris la différence entre SFTP et FTPS. Il faudra que tu me réexpliques la prochaine fois qu’on se voit, mais utilise FTPS pour le prototype.
Une fois que tu auras terminé, il faudra que tu m’envoies tes fichiers de configuration (des services web et FTP, ainsi que de netfilter et Fail2Ban) pour que je voie comment fonctionne ton prototype.

Très bonne journée à toi,

Aurélie Fernandez

Pièces jointes :

[Arborescence des sources du vhost extranet](https://s3-eu-west-1.amazonaws.com/course.oc-static.com/projects/ASR_P5_Services_web_securises/extranet.rainbowbank.com.tar.gz)
[Arborescence des sources du vhost admin](https://s3-eu-west-1.amazonaws.com/course.oc-static.com/projects/ASR_P5_Services_web_securises/admin.rainbowbank.com.tar.gz)
[Compte rendu de réunion Prototype EXTRANET](https://s3-eu-west-1.amazonaws.com/course.oc-static.com/projects/ASR_P5_Services_web_securises/Compte+rendu+de+reunion+Prototype+EXTRANET.pdf)
 Ça y est, vous avez toutes les informations nécessaires pour vous lancer dans la création de ce prototype. À vous de jouer !

 
Livrables
Les fichiers de configuration du service web au format ZIP.
le fichier de configuration principal ;
les fichiers de configuration de chaque vhost ;
les fichiers de configuration des modules supplémentaires ;
les fichiers pour la génération du certificat SSL auto-signé (fichier CSR de request + clé privée + certificat ou bundle PEM).
Le fichier de configuration du service FTPau format txt.
Les fichiers de configuration du filtrage netfilter et de Fail2Ban au format.txt.