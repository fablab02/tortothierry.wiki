Welcome to the tortothierry wiki!  
Ajustement de la vitesse de rotation des servomoteurs :  
dans le code du fichier .ino repérez les lignes suivantes :  
const int MAX_ARRIERE=1100; // largeur impulsion pour position ANGLE_MIN degrés du servomoteur ; min=1000  
const int ARRET=1490; // largeur impulsion pour position ANGLE_MEDIANE degrés du servomoteur  
const int MAX_AVANT=1700; // largeur impulsion pour position ANGLE_MAX degrés du servomoteur ; max=2000  
const int DISTANCE_STOP=15;//distance à laquelle il faut changer de direction en cm   

Quand la tortue est sur le dos tête en haut, le servomoteur situé à votre gauche est celui qui tourne en marche arrière et est donc piloté par la variable MAX_ARRIERE, si vous voulez accélérer vous devez diminuer la valeur. La valeur maximale admissible est 750.
Le moteur situé à droite est piloté par la variable MAX_AVANT, pour accélérer vous devez augmenter la valeur avec un maximum de 2250.
La valeur médiane de 1490-1500 arrêtera vos moteurs.
Suivant les réactions de votre tortue vous devez ajuster les 2 variables.  
  