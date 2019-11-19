* Beaucoup de ramassage des ordures (petit toutes les dix secondes, gros un peu plus rarement)
* De nombreux avertissements donnés par l'IDE
* setCouleur et les _threads_ _PaintingAnts_ prennent le plus de CPU
* la classe _java.awt.Color_ prend le plus de mémoire
* plantage avec la fonction _Recharger_ sur la ligne `mGraphics.clearRect(0, 0, mDimension.width, mDimension.height);` (CPainting.java:126)
* la pause gèle le programme puis il ne répond plus
### sans ants_worst.html
* 15 % de CPU 
* Heap de 70 Mo
* entre 23000 et 25000 rafraîchissements par seconde
### avec ants_worst.html
* 20 % de CPU 
* Heap de 650 Mo
* entre 5000 et 10000 rafraîchissements par seconde