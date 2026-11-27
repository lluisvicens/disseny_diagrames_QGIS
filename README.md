# Disseny de diagrames a QGIS: Layout

La branca de desenvolupament 4.x de QGIS ofereix la possibilitat d'incorporar un o més gràfics a un layout o disseny cartogràfic. Per incloure un gràfic es pot fer indistintament des de la barra d'eines (*Add Chart*) o bé des del menú *Add Item > Add Chart*.

Així doncs, en una pàgina de layout qualsevol, es selecciona l'eina en qüestió i es dibuixa un marc que, posteriorment, caldrà ajustar i modificar-ne tots els detalls:

![image](/imatges/d1.gif)

A continuació, i tenint el nou element seleccionat, cal accedir a les seves propietats i configurar els diferents aspectes generals i de detall:

* La primera qüestió a definir és el tipus de gràfic a confeccionar: de **barres**, de **línia** o bé, de **formatgets**.

![image](/imatges/d2.png)

* Havent escollit el diagrama de barres, cal fer un clic sobre el botó *Modify Chart Properties...*, per poder anar ajustant tots els paràmetres del gràfic. En primer lloc, cal ajustar la longitud dels eixos del gràfic. És a dir, quin és el rang de valors a considerar en cadascun dels eixos. En el cas de l'exemple actual, en l'eix de les X s'hi representarà una variable categòrica com és el nom del districte de la ciutat de Barcelona, mentre que, en l'eix de les Y s'hi representarà el total d'activitats econòmiques censades en cadascun dels districtes de la ciutat.
  
* Així doncs, es poden deixar els valors de l'eix de les X tal i com apareixen per defecte, i ajustar els valors de l'eix de les Y al valor mínim (3200) i màxim (15000) de la variable a representar:

![image](/imatges/d3.png)

* Sense abandonar les propietats del gràfic, a l'apartat *Symbols list* cal escollir o definir l'aspecte visual que tindran cadascuna de les barres del gràfic. I en l'apartat *X Axis*, ajustar les característiques d'aquest eix. Així doncs, en tractar-se d'un eix on es representarà un valor qualitatiu, caldrà desplegar el paràmetre *Axis type* i escollir el valor **Categorical**. La resta de valors es poden deixar, per el moment, tal qual apareixen. Serà més tard, a la fase final del disseny del gràfic que potser serà necessari fer-hi cap de nou, per tal de modificar aspectes relacionats amb la tipologia de font, ubicació de les etiquetes, etcètera.

![image](/imatges/d4.png)

* Més avall, a l'apartat *Y Axis*, cal definir la disposició dels intervals (i de les seves corresponents línies al gràfic). Tenint en compte els valors mínim i màxim de la sèrie que es vol representar, es pot definir que el *Major interval* sigui de **5000** i el *Minor interval*, de **1000**. Les etiquetes (*Label interval*) es poden ubicar en intervals de **2500**. Més avall, a l'apartat *Chart Area* se li pot assignar una opacitat al valor de *Background*, del **10%**.

![image](/imatges/d5.png)

* Amb aquests ajustos inicials, el gràfic de barres mostrarà l'aspecte que es pot veure a continuació. El següent pas, consistirà en dotar de valors concrets a cadascun dels eixos.

![image](/imatges/d6.png)

* A l'apartat general de les propietats de l'element de gràfic, caldrà centrar ara l'atenció a l'apartat *Data Source*. És aquí on caldrà especificar l'origen de les dades que es volen representar. Per a l'exemple actual, al panell de capes de QGIS, existeix una capa que conté un recompte (*count points in polygon*) dels establiments dedicats a l'activitat comercial, per a cada districte de la ciutat. La capa dels districtes és una capa derivada de la dissolució (*dissolve*) dels polígons de barri que comparteixen idèntic valor pel que fa a la variable que conté el nom del districte al qual pertany. Així doncs, cal obrir el desplegable *Layer* i seleccionar la capa en qüestió: **activitats_districte**. Si es vol que les barres apareguin ordenades per valor, cal activar la casella *Sort by* i escollir el camp que conté el valor a representar: **NUMPOINTS**.

![image](/imatges/d7.png)

* A continuació, cal fer un clic sobre el botó *Modify series* i escollir les variables que volem representar en cadascun dels eixos. El nom del districte a l'eix de les X, que és el que anteriorment s'ha definit com a categòric, i el recompte de comerços per districte a l'eix de les Y. Just en incorporar el nom de la variable a l'apartat *Y-axis* s'actualitzarà el contingut del gràfic. Com que les etiquetes dels noms dels districtes no són llegibles a l'eix de les X, cal tornar a les propietats generals del gràfic i, en l'apartat *Main Properties*, activar la casella **Flip axes**.

![image](/imatges/d8.png)

* Per acabar, ja només quedarà ajustar els aspectes estètics del gràfic, així com l'emplaçament de tots els elements visibles a la composició de mapa, abans de donar el treball per finalitzat, i exportar el resultat a format d'imatge.

![image](/imatges/d9.png)
