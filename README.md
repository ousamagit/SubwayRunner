# Subway Runner

Un jeu de course sans fin en 3D réalisé avec Unity 6 (6000.3.28f1). Vous courez sur une voie ferrée en vue à la première ou troisième personne, vous esquivez les trains et les obstacles, vous ramassez des pièces et des bonus, et vous essayez de battre votre meilleur score.

## Ouvrir le projet

1. Ouvrez le dossier du projet avec Unity 6000.3.28f1.
2. Ouvrez `Assets/Scenes/Game.unity` puis appuyez sur Play.

Packages utilisés : Input System 1.14, Unity UI, TextMeshPro.

## Comment jouer

* Appuyez sur **Espace** pour commencer. Appuyez de nouveau sur Espace après une collision pour recommencer.
* La voie compte 3 couloirs. Changez de couloir pour éviter les trains, sautez par-dessus les barrières basses et faites une roulade sous les panneaux hauts.
* Chaque pièce rapporte 10 points. La distance rapporte aussi des points (1 point par mètre).
* Le jeu accélère et les sections deviennent plus difficiles au fil de la course (la vitesse passe de 10 à 28 m/s sur 3000 m).
* Toucher un obstacle ou un train met fin à la partie. Votre meilleur score est sauvegardé d'une session à l'autre.

### Obstacles

|Obstacle|Que faire|
|-|-|
|Barrière basse|Sauter|
|Panneau haut|Rouler (roulade)|
|Train à l'arrêt|Changer de couloir|
|Train en mouvement|Changer de couloir ; il se met à rouler vers vous quand vous approchez|

### Bonus (10 secondes chacun)

|Bonus|Effet|
|-|-|
|Aimant|Attire vers vous les pièces situées à moins de 5 m|
|Bottes de saut|Double la hauteur de saut|
|Multiplicateur de score|Score x2 (distance et pièces)|

Ramasser deux fois le même bonus relance son compteur. Des bonus différents peuvent être actifs en même temps. La barre en bas de l'écran indique combien vous en avez ramassé et le temps restant.

## Commandes

|Action|Clavier|Manette|
|-|-|-|
|Démarrer / recommencer|Espace|A / bouton Sud|
|Aller à gauche|A ou flèche gauche|Croix directionnelle gauche|
|Aller à droite|D ou flèche droite|Croix directionnelle droite|
|Sauter|W, flèche haut ou Espace|A / bouton Sud, croix haut|
|Rouler|S ou flèche bas|Croix directionnelle bas|
|Changer de vue (première / troisième personne)|C|Y / bouton Nord|

## Structure du projet

```
Assets/Scripts/
  Core/      GameManager, ScoreTracker, BestScoreStore, DifficultyCurve, PlayerCamera, Guard
  Player/    RunnerController, RunnerInput, RunnerCollisions
  Track/     TrackGenerator, Chunk, Obstacle, Coin, MovingTrain, Building, Spinner
  PowerUps/  PowerUpManager, PowerUpPickup, IPowerUp, PowerUpFactory, Magnet / JumpBoots / ScoreMultiplier
  UI/        HUD, PowerUpBar
```

## Bugs connus et limites

* Pas de menu pause, ni de son ni de musique.
* On ne peut pas sauter ou rouler de nouveau avant d'avoir atterri, et on ne peut pas rouler en l'air.
* Le meilleur score est stocké avec PlayerPrefs, uniquement sur votre ordinateur.

