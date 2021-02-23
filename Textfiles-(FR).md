# Générale

Il doit y avoir 4 documents texte dans le répertoire des fichiers JAR.

Ces 4 fichiers texte sont :
* key.txt
* clans.txt
* games.txt
* tchannel_music.txt

# Description

## key.txt

Dans key.txt, le jeton du bot est stocké. Il est simplement inséré dans la première ligne. 

## clans.txt

Plusieurs clans peuvent exister. Une ligne par nom de clan est utilisée dans le document texte. Ils doivent porter le même nom que sur le serveur Discord. Dès qu'un utilisateur rejoint un clan, il sera retiré de l'ancien clan, s'il existe.

## games.txt

Il peut y avoir plusieurs groupes de jeu. Une ligne est utilisée par nom de groupe dans le document texte. Ceux-ci doivent avoir le même nom que celui du serveur Discord. Un utilisateur peut appartenir à plusieurs groupes de jeu.

## tchannel_music.txt

Ce fichier texte stocke les identifiants des chaînes de texte qui doivent accepter la commande musicale. Une ligne est utilisée par ID de canal. Les commentaires peuvent être faits avec le hachage -> #.