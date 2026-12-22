# Rembobine

Jeu de soirée, à deux ou en groupe : l'un enregistre une phrase, l'autre l'écoute **à l'envers**, l'imite, puis découvre son imitation remise à l'endroit. Score 3 / 1 / 0, rôles inversés à chaque manche.

- Mode « Fête » de 3 à 6 joueurs : chacun imite la phrase du joueur précédent, puis enregistre la sienne pour le suivant. Classement après chaque manche ; prénoms et scores séparés de la partie à deux.
- Une couleur par joueur en haut de l'écran, et une couleur par action en bas : jaune pour écouter, rouge pour enregistrer. Un écran « Passe le téléphone à… » sépare les deux joueurs.
- Enregistrement micro direct dans le navigateur (MediaRecorder) : MP4/AAC sur iPhone/iPad, WebM/Opus sur Android.
- L'enregistrement s'arrête tout seul après un silence (1,5 s pour la phrase, 2 s pour l'imitation) ; le bouton Arrêter et la limite de 15 s restent disponibles.
- Inversion et ralenti faits avec Web Audio, rien n'est envoyé sur Internet.
- Mode « Défi chrono » : 3 écoutes max du modèle, +1 point bonus si la manche est réussie.
- Installable sur l’écran d’accueil (« Partager › Sur l’écran d’accueil » sur iPhone/iPad, bouton « Installer » sur Android), jouable hors ligne.

Le site est servi par GitHub Pages depuis la branche `main`.
