# En cas de problèmes...

Le [README](https://github.com/flyingeek/editolido) est la référence.

## Si cela concerne un OFP spécifique :

 - envoyez le moi (Ici en ouvrant un ticket dans [Issues](https://github.com/flyingeek/editolido/issues) ou sur le forum [Yammer - Maps.me](https://www.yammer.com/airfranceklm.com/groups/5475890)).

## Si vous êtes un nouvel utilisateur :

 - suivez scrupuleusement la dernière version du Tuto Lido2Mapsme+ car si l'utilisation est simple, l'installation est assez complexe. Vous pouvez recommencer à zéro si nécessaire en supprimant l'app Editorial et l'app Workflow.

## Si cela fonctionnait, mais ne marche plus du tout:

Essayez de nouveau après chacune des étapes  suivantes:

  _Note: réinstaller veut dire supprimer l'ancienne version puis installer la nouvelle_
 
 1. Consultez le forum [Yammer - Maps.me](https://www.yammer.com/airfranceklm.com/groups/5475890), le pb est peut être déjà signalé.
 1. Si installé, supprimez ou renommez le fichier WPTS_OCA de Editorial, il se peut qu'il soit corrompu.
 1. Remplacez les *workflows pour Workflow* à partir des [liens de ce README](https://github.com/flyingeek/editolido#installation)
 1. Assurez-vous d'utiliser la dernière version du module editolido (_Mise à jour auto_ doit être sur ON dans la première action des workflows dans Editorial, ne tenez pas compte de la version donnée dans le champ _URL_). Le fichier `editolido/data/editolido.local.cfg.json` dans Editorial vous indique la version installée.
 1. Effacez le dossier editolido dans Editorial, il sera téléchargé à nouveau.
 1. Assurez-vous de ne pas avoir plusieurs workflows Editorial avec le même nom, dans le cas contraire, les réinstaller à partir des [liens de ce README] (https://github.com/flyingeek/editolido#installation).
 1. Si pas déjà fait à l'étape précédente, réinstallez les dernières versions des workflows Editorial (vous devrez refaire vos réglages).
 1. si ça ne fonctionne toujours pas, effacez encore une fois le dossier editolido puis relancez python en redémarrant Editorial après l'avoir _tué_ (double click sur le bouton _Home_ de l'Pad et balayer l'app Editorial vers le haut)
 1. si vous n'utilisez Workflow et Editorial que pour ces workflows, supprimez les apps Workflow et Editorial et recommencez l'installation en suivant la dernière version du Tuto Lido2Mapsme+.
 1. je donne ma langue au chat :-)