**Qu'est ce que c'est qu'une carte Raspberry PI?**

Le Raspberry Pi est un nano-ordinateur monocarte à processeur ARM conçu par le créateur de jeux vidéo David Braben, dans le cadre de sa fondation Raspberry Pi2.

![Carte Raspberry PI modèle B](http://fr.wikipedia.org/wiki/Raspberry_Pi#/media/File:RaspberryPi.jpg)

Cet ordinateur, qui a la taille d'une carte de crédit, est destiné à encourager l'apprentissage de la programmation informatique2 ; il permet l'exécution de plusieurs variantes du système d'exploitation libre GNU/Linux et des logiciels compatibles. Il est fourni nu (carte mère seule, sans boîtier, alimentation, clavier, souris ni écran) dans l'objectif de diminuer les coûts et de permettre l'utilisation de matériel de récupération.

**Que faut il avoir pour pouvoir l'utiliser?**

Tout d’abord, avant d’utiliser votre Raspberry Pi, il vous faudra :
* une carte SD(minimum 8 Go pour être à l’aise) ;
* un câble Ethernet;
* un chargeur de smartphone (micro-USB vers USB) ;
* un clavier et une souris USB tandard ;
* un hub USB avec alimentation séparée (si vous voulez brancher d’autres périphériques)

Manque plus que de quoi le connecter à votre écran !
* Pour un écran avec entrée VGA : prenez ce câble et cet adaptateur 
* Pour un écran avec entrée DVI : prenez ce câble 
* Pour un écran avec entrée HDMI : prenez ce câble 

Comme vous le savez sans doutes, la carte SD est ce qui fera office de mémoire de masse sur le Raspberry Pi, tout comme un disque dur d’ordinateur. C’est donc là-dessus que sera stocké le système d’exploitation, et à priori, vos documents, photos, musiques, vidéos… (sauf si vous avez acheté un hub USB et un disque dur supplémentaire).
Nous allons donc commencer par télécharger le système d’exploitation, qui est en fait une distribution de Linux qui s’appelle Raspbian. Cette distribution est une version modifiée (adaptée pour le Raspberry Pi) de Debian, qui est utilisée sur la grande majorité des serveurs de sites Internet. Rendez-vous sur cette page [Mirroirs](https://www.raspberrypi.org/downloads/) , et repérez la section Raspbian “wheezy”. Vous pouvez télécharger l’image (compressée dans un ZIP) directement ou par Torrent.

**Comment préparée la carte SD à recevoir la Raspbian?**

On télécharge le logiciel gratuit Win32 Disk Imager, pour la plate-forme windows, qui vous permettra d’inscrire le système d’exploitation sur la carte SD (un simple copier-coller dans l’explorateur ne suffit pas).
Extrayez le logiciel et l’image de Linux de leurs archives respectives, et lancez le petit logiciel (pas d’installation). Pour copier l’image sur la carte SD, c’est très simple : sélectionnez l’image de Linux que vous avez extraire (en .img), choisissez la lettre de votre lecteur de carte SD (attention à bien sélectionner la bonne lettre ! Vérifiez dans le Poste de Travail), puis cliquez sur Write. Validez l’avertissement de sécurité, et attendez la fin de la copie.

