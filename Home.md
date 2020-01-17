# **|_TestInc1000_|**

Questo è l'esercizio sui thread svolto in classe.

Questa volta in questo esercizio sui thread al posto di estendere la classe thread, ho implementato l'interfaccia RUNNABLE, questo metodo ci permette l'ereditarietà multipla, ovvero possiamo ereditare da più interfacce, altrimento avremmo potuto estendere una sola classe.

Durante l'esecuzione di questo progetto c'è la possibilità di inbatterci con un conflitto, ovvero una alterazione del risultato finale, cioè : che mentre il primo thread incrementa la variabile, nel ristamparla nell'allocazione di memoria, la CPU tolga il controllo, cedendolo ad un altro thread, questo comporta il fatto che una incrementazione venga saltata, perche quando il controllo della CPU ritornerà al primo thread, esso incrementerà il contatore di nulla.

_es_:

thread 1-

**prende il controllo della CPU**

incrementa la variabile di 1 (cnt = 15 + 1)
cnt=16

*il controllo della CPU passa all'altro thread*

thread 2-

**prende il controllo della CPU**

incrementa la variabile di 1 (cnt = 15 + 1)

inserisce il valore ottenuto nella variabile d'ambiente (cnt = 16)

thread 1-

**prende il controllo della CPU**

inserisce il valore ottenuto nella variabile d'ambiente (cnt = 16)

##
Osservando l'esempio possiamo notare come il risultato finale dovesse essere 17, ma otteniamo 16 perche l'incrementazione del thread 1 viene saltata, perchè non riesce a inserire il valore incrementato nella variabile di classe, quindi il thread 2 legge lo stesso valore che legge il thread 1, di conseguenza entrambi i thread porteranno la variabile di classe a 15 + 1 = 16.
 
