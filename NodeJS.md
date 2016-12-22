# NodeJS

_NodeJS ci permette di usare Javascript anche per il codice backend, NodeJS è single-thread con un cuore asincrono, NodeJS è EventDriven ed esegue il codice concorrentemente grazie all'event-loop. NodeJS è veloce, grazie all'engine Google V8 ed al sistema I/O non bloccante. NodeJS è immediato (ma non semplice per la sua natura asincrona). L'ordine temporale va oltre al pensiero logico della programmazione sincrona e del nostro modo di pensare. E' questo lo scoglio da superare._
Javascript è sincrono, NodeJS è asincrono.

Concetti da avere ben in mente per affrontare NodeJS: function come first-class citizen, callback, promise, ereditarietà prototipale, moduli, scope, closure sono concetti di Javascript, mentre sono relativi all'architettura NodeJS i concetti che stanno dietro [libvu](http://libuv.org) (la libreria scritta in C che interagisce con il Sistema Operativo), V8 (sincrono) che esegue il codice Javascript, l'event loop che gira internamente a libvu e costantemente controllato da libvu insieme alla coda degli eventi (event queue), ciò che esce dalla event queue passa a V8 e, se è un evento a cui è associata una callback, alla callback javascript che verrà eseguita nel momento in cui V8 termina l'attuale codice in esecuzione, in quanto V8 è sincrono. Questo sistema di gestione eventi di libvu è un meccanismo simile a quello che implementano i browser e che permette a Javascript di essere "asincrono" (es. chiamata Ajax o il setTimeout). Ma tutta questa architettura fa si che V8-libvu-NodeJS sia una architettura event-driven non bloccante per operazione di I/O. Tutte quelle operazioni di accesso ai file, accesso ad un database, accesso a dati via internet, avvengono a basso livello e gestiti grazie a libvu e al suo sistema di eventi e alla abilità di chiamare del codice Javascript tramite l'Event Emitter che vedremo più avanti.

__Libuv__: E' la libreria C che implementa l'event loop di Nodejs, la modalità asincrona della piattaforma, inoltre funge da libreria astratta per facilirare l'accesso ai vari sistemi operativi, come l'interazione al filesystem, sockets, eventi di sistema, database e threads.
__V8__: La libreria in C++ di Nodejs che "estende" Javascript fornendo una API che ci permette di creare oggetti, chiamare funzioni, ecc...

L'installazione di NodeJS ci fornisce oltre al comando node (un ambiente REPL), anche l'utilissimo Node Package Manager (npm) per l'installazione e creazione di moduli.
Per la creazione di un progetto utilizziamo il comando: npm init. Questo comando ci genera il file __package.json__ con i dettagli del progetto e i moduli che andremo ad installare sempre con il comando npm.

Alcune funzionalità sono disponibili a livello globale per Javascript, e quindi non ho bisogno di includere dei file esterni, come ad esempio l'uso di Buffer o \_\_dirname: [Global Objects](https://nodejs.org/api/globals.html#globals_global_objects)

### Convenzioni

La prima convenzione che mi appunto è quella detta Error-First Callback: il primo parametro di una callback è un parametro di errore, se non ci sono errori allora il suo valore sarà null.

*Sezione in lavorazione*

