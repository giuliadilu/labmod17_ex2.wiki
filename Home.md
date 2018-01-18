TUTORIAL EX2- MOBILE VITTSJO IKEA

1-Pezzo per montaggio quadrato con buco:
Ho iniziato creando un box cubico
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine-.jpg)

Ho poi proseguito dividendo ogni faccia in quattro quadrati, utilizzando il comando tesselate
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/tesselate.jpg)

Successivamente tramite Edit Poly-->Edges-->Create ho creato le diagonali di ogni quadrato creato, e con Edit Poly-->Vertex ho selezionato il vertice centrale e applicato il comando chamfer
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/tesselate.jpg)

Poi ho sistemato il cubo d'origine togliendo la faccia posteriore e modificando quella superiore per conferirgli una forma simile al pezzo da creare: ho selezionato la faccia superiore e ho applicato scale verso l'interno
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/tesselate.jpg)

Alla fine di queste operazioni ho dato un gruppo di appartenenza a ogni faccia della figura e ho applicato il turbosmooth con una iterazione e con gli smoothing groups attivati.



2-Vite bombata
Ho iniziato da un cilindro di dimensioni simili a quelle della vite da creare
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/1.jpg)

Ho selezionato i vertici in alto del cilindro e con il comando chamfer ho creato la bombatura della vite
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/2.jpg)

Successivamente ho creato la parte posteriore della vite. Da dynamic objects, ho selezionato "spring" e ho realizzato un numero di giri simili a quelli della vite originale. Ho eliminato lo spessore interno e ho unito con il comando bridge gli estremi superiori e inferiori della figura.
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine-%20(2).jpg)

Ho selezionato tutti gli edges e con il comando bridges ho unito tutta la figura creando una sorta di cilindro 
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine--.jpg)
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine---.jpg)

Tenendo selezionate le stesse facce del solido, con il comando bevel ho regolaz
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine----.jpg)

Tenendo selezionati gli esdges posteriori della figura, ho attivato il comando allign z allineando la figura e ripetendo l'operazione per la parte superiore
https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine-----.jpg

Con gli stessi edges selezionati ho attivato il comando cap poly per chiudere la figura solo nella parte posteriore
![](https://github.com/giuliadilu/labmod17_ex2/blob/master/img/tutorial/Immagine------.jpg)

Successivamente ho unito le due parti con il comando bridges tra gli edges.


