# Corniche Cup

Course de karts à deux, en ligne, sur le même circuit. Vous voyez la même course, au même moment. Un fichier HTML, pas d'installation, pas de compte.

## Jouer
1. Choisissez votre pilote (six pilotes, trois caractéristiques chacun : vitesse, accélération, maniabilité).
2. Un joueur clique sur « Créer une course », envoie le lien. L'autre l'ouvre.
3. L'hôte lance la course : compte à rebours commun, trois tours.

## Commandes
- Ordinateur : flèches ou WASD pour conduire, Espace ou E pour utiliser l'objet.
- Téléphone : ◀ ▶ pour tourner, accélération automatique, bouton objet à gauche.

## Objets
Passez sur une boîte jaune pour recevoir un objet au hasard : turbo, banane, carapace, bouclier. Chaque joueur reçoit ses propres objets, et les deux voient ce qui est lâché sur la piste.

## Technique
- Three.js (rendu 3D), PeerJS (connexion WebRTC entre les deux navigateurs).
- Chaque navigateur simule son propre kart et envoie sa position 20 fois par seconde. Les boîtes et les impacts sont résolus localement, puis synchronisés.
- Le décor est généré avec une graine fixe : les deux joueurs voient le même paysage.
