[Lido2Mapsme+ pour Workflow]: https://flyingeek.github.io/editolido/workflows/lido2mapsme-workflow.html
[Lido2Mapsme+ pour Editorial]: https://flyingeek.github.io/editolido/workflows/lido2mapsme-editorial.html
[Lido2Gramet+ pour Workflow]: https://flyingeek.github.io/editolido/workflows/lido2gramet-workflow.html
[Lido2Gramet+ pour Editorial]: https://flyingeek.github.io/editolido/workflows/lido2gramet-editorial.html
[Revoir Gramet pour Workflow]: https://flyingeek.github.io/editolido/workflows/revoir_gramet-workflow.html
[Lido2AvenzaMaps+ pour Workflow]: https://flyingeek.github.io/editolido/workflows/lido2avenzamaps-workflow.html
[Lido2AvenzaMaps+ pour Editorial]: https://flyingeek.github.io/editolido/workflows/lido2avenzamaps-editorial.html

L'historique le plus récent est visible sur le [README](https://github.com/flyingeek/editolido).

Voici l'historique antérieur:

##v1.1.2
  - nom des points des tracks ajoutés
  - fix pour FAOR (JNB) non reconnu par Ogimet et utilisation de FAGM à la place

##v1.1.0
  - **Mise à jour requise des workflows** [Lido2Mapsme+ pour Editorial][] et [Lido2Gramet+ pour Editorial][], pensez à noter vos paramétrages si besoin.
  - Lido2Mapsme+ se recentre sur la cartograhie en mode déconnecté, donc plus de route Ogimet.
  - Lido2Gramet+ nécessitant déjà d'être connecté pour récupérer le Gramet, il récupère aussi les NOOA SIGMETs (paramétrable).
  - En sortie Lido2Gramet+ génère un KML, il est donc proposé par Workflow d'ouvrir ce dernier dans Mapsme, mais il est toujours possible de juste afficher l'image du Gramet en désactivant les SIGMETs et Ogimet.
  - La consultation des KML sous Google Earth respecte les choix de couleurs et de PINs, l'épaisseur des lignes a été augmentée à (width=6).
  
  *Rq: Workflow a un bug lorsque le clipboard est vide et Lido2Gramet+ se bloque. En attendant la mise à jour de l'app Workflow, il est recommandé de lancer Lido2Mapsme+ en premier, vous aurez ainsi la route mPilot dans le clipboard.*

##v1.0.6
 - KML renders nicely in Google Earth

##v1.0.5
 - Fix Gramet utc timestamp

##v1.0.4
 - Fix pour les OFP du MC
 - Fix dans le cas où la sauvegarde de l'input était sur OFF

##v1.0.3
 - Compatibilité avec le workflow Lido2Gramet+ (voir ci-dessus).
 - Il est conseillé de mettre à jour [Lido2Mapsme+ pour Workflow][] car il est mieux programmé.

##v1.0.2
 - Première mise à jour automatique, je touche du bois :-)
 - Le track du FPL est affiché en entier avec pin à chaque extrémité
 - correction d'un bug sur la couleur du dégagement

##v1.0.1
 - Configurable (dans Editorial, éditez le workflow)
 - Possibilité de tracer la route Ogimet (OFF par défaut, mais configurable) pour le futur workflow GRAMET.
 - Archivage des données en entrée et du KML en sortie (ON par défaut)
 - Le lancement de Mapsme intervient dans l'app Worflow iso Editorial
 - mise à jour automatique du module (ON par défaut)
 - affichage possible de la route du dégagement (off par défaut)
 - Les bugs connus sur les derniers OFP sont corrigés
