Vous travaillez actuellement chez BeeSafe, une startup d’assurance, en tant qu’administrateur systèmes et réseaux. Vous faites partie de l’équipe qui gère l’exploitation des sites web de la startup. Vous êtes responsable de la mise à disposition de leurs moyens informatiques, ainsi que du maintien en condition opérationnelle de leur infrastructure.

Logo de BeeSafe
Logo de BeeSafe
Un nouveau site web basé sur des technologies open source va être déployé, et il a été choisi de l’installer via une architecture 3-tiers pour faciliter le déploiement. Votre rôle est de mettre en place toute l’infrastructure qui hébergera les 3 services de cette architecture.

Vous recevez un mail de Marie Picard, votre contact à l’agence web, qui vous livre la première version du site.

 

De : Marie Picard
À : Arthur Bouhier, Vous
Objet : Livraison du site web

Bonjour,

Vous trouverez dans la branche master de [ce repository](https://github.com/OpenClassrooms-Student-Center/ASR-P4-BeeSafe) la première version de votre nouveau site web.

Celui-ci utilise la stack LAMP traditionnelle pour fonctionner. Il faudra la répartir via une architecture 3-tiers :

une machine pour héberger le service web avec Apache 2.4 et PHP 8.0 ;
une machine pour héberger le service MySQL 8.0 ;
et une machine pour héberger le service DNS avec Bind9 pour le référencer à l’adresse http://www.beesafe.co.
Cependant, sur cette première version, seul le site web sera fonctionnel.

La semaine prochaine, nous vous enverrons les scripts SQL de création de la base de données et des données.

Vous en souhaitant bonne réception,

Marie Picard

 

En attendant la livraison des scripts, vous commencez le déploiement du site sur la stack LAMP en architecture n-tiers.

 



 

Une semaine plus tard, vous recevez un nouveau mail de l’agence web qui vous livre les scripts SQL de création de la base de données, ainsi que les données du site web.

 

De : Marie Picard
À : Arthur Bouhier, Vous
Objet : Livraison des scripts SQL

Bonjour,

Vous trouverez, dans la branche “SQL” de [ce repository](https://github.com/OpenClassrooms-Student-Center/ASR-P4-BeeSafe/tree/sql), les scripts SQL de création des tables dans votre base de données, ainsi que les scripts SQL à jouer afin de remplir la base avec les données.

Vous en souhaitant bonne réception,

Marie Picard

 

Juste après, un nouveau message sur Slack d’Arthur, votre directeur technique :

 

Arthur : Hello, tu as vu le nouveau mail de Marie ? Du coup tu peux créer la base de données, puis un compte d’exploitation sur MySQL qui aura les accès CRUD à cette base, et enfin jouer les scripts de création de tables et d’insertion de données de l’agence. 

Il faudra ensuite configurer le site web avec les informations de connexion à MySQL pour que le site web puisse lire les informations de la base de données. 

Vous : OK, merci pour les infos, je vais m’occuper de ça. Tu me recommandes quoi comme stack technique ?

Arthur : L’architecture doit être déployée avec une stack LAMP. Tu peux la mettre en place avec des VM, mais si tu préfères tu peux aussi cloisonner les 3 services avec Vagrant ou avec des containers Docker. À toi de voir ce qui t’arrange. 

Il faudra aussi que je puisse voir la configuration que tu as choisie. Dès que c’est prêt, envoie-moi les fichiers de configuration du service DNS et du service HTTP, et les fichiers pour la création et la configuration de la base.

Vous : OK, je m’en occuperai. Ce serait peut-être bien de tout documenter, non ?

Arthur : Effectivement, j’allais t’en parler ! Une fois que tu auras fini l’installation, j’ai besoin que tu fasses un schéma de l’architecture du site avec les différents composants (Apache, PHP, MySQL, Bind9). Il faudra aussi indiquer sur le schéma les différents flux de connexion entre les composants, les ports et adresses IP utilisés et les différentes versions choisies, pour que l’équipe d’exploitation puisse mettre à jour le dossier d’exploitation. Merci :)

Vous : Super clair, je m’occupe de ça.

Maintenant que votre site est déployé, vous pouvez créer la base de données et lancer les scripts SQL de création des données, ainsi que documenter votre architecture.

 
Livrables
Les fichiers de configuration DNS qui intègrent le nom de domaine, nommés au format txt, 
Les fichiers de configuration du service HTTPD (Apache) qui intègrent le virtual host hébergeant le site au format txt,
Le script SQL qui a permis de créer le compte d’exploitation de la base de données
 Le fichier de configuration des sources du prototype modifié pour intégrer les identifiants de connexion à la base de données
Le schéma de l’architecture 3-tiers au format pdf.