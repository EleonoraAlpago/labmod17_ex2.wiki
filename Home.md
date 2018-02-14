http://www.ikea.com/it/it/catalog/products/10257448/
## Modellazione arredo IKEA
### Modellazioni piani con fori
Partendo da un piano si aggiungono dei loop molto vicino ai bordi per garantire una forma squadrata una volta applicato il turbosmooth
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/1a.png)
Si creano 3 loop orizzontali ed altrettanti posti perpendicolarmente a questi, i quali creano un quadrato composto da altri quattro quadrati. Il quadrato grande conterrà infine il foro
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/2a.png)
Selezionando il vertice centrale si usa il comando _chamfer_ si viene a creare un'ulteriore faccia a forma di rombo
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/4a.png)
Con il comando _extrude_ si crea la profondità del foro
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/5a.png)
Vanno aggiunti dei loop nelle vicinanze del bordo inferiore e di quello superiore per garantire un angolo non eccessivamente smussato una volta applicato il _turbosmooth_
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/7a.png)
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/6a.png)
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/8a.png)
Lo stesso procedimento viene usato per creare i buchi in tutte le altre tavole che compongono l'arredo.
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/9a.png)
### Modellazione vite autofilettante (114928)
Per la modellazione della vite si parte da un cilindro a base esagonale e da una spring adattata al contorno
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/1b.png)
La parte superiore viene modellata selezionando il bordo superiore ed utilizzando i comandi _move_ e _scale_  per creare la giusta forma.
Per i fori è stato utilizzato il comando _inset_ su di una faccia dell'esagono; la nuova faccia creata viene ridimensionata ed in seguito estrusa verso l'interno nel senso dell'asse x.
Lo stesso procedimento si ripete per tutti i buchi della parte superiore.
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/2b.png)
La parte finale viene modellata sempre a partire dal bordo superiore
https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/22b.png
Per il foro a forma di croce sono stati uniti i vertici opposti della faccia esagonale superiore, in modo da crearne la forma. Le facce che compongono la croce sono state estruse verso il basso in modo da creare la cavità.
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/3b.png)
Serve aumentare il valore di _crease_ a 1 per i segmenti retti che formano la croce in modo da mantenerli tali una volta applicato il turbosmooth.
![](https://github.com/EleonoraAlpago/labmod17_ex2/blob/master/img/tutorial/4b.png)