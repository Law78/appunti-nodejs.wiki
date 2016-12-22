## Middleware

[Middleware Ufficiali Express](https://github.com/senchalabs/connect#middleware)
Un middleware è una funzione che implementa una logica, la cui signature è del tipo function(request, response, next). La funzione next è la chiamata al successivo middleware (se previsto). Può passare un parametro che viene interpretato, dal successivo middleware, come un errore. Express si compone di tutta una serie di middleware che, a cascata e in ordine di dichiarazione, vengono eseguiti per arrivare dalla richiesta alla risposta.
Nella creazione del nostro server Express abbiamo utilizzato il middleware body-parser che, analizzato il body della request, popola il body per un accesso più facile rispetto a ciò che otterremmo utilizzado semplicemente url.
Morgan è un middleware per creare dei LOG in console. Può essere configurato con dei preset, in questo caso utilizzo 'dev' come preset.

Andiamo a definire i middleware di gestione dell'errore, inserendo in fondo al nostro file index.js (e prima della module.exports) il codice seguente. Qui si evidenza l'uso di next con il passaggio di un errore (POSSO SOLO PASSARE ERRORI CON NEXT):

```js
app.use(function(req, res, next) { 
  var err = new Error('Page Not Found'); 
  err.status = 404; 
  next(err); 
}); 
 
// error handlers 
 
// development error handler - stampa lo stacktrace 
if (app.get('env') === 'development') { 
  app.use(function(err, req, res, next) { 
    res.status(err.status || 500); 
    res.render('pages/error', { 
      message: err.message, 
      error: err 
    }); 
  }); 
} 
 
app.use(function(err, req, res, next) { 
  res.status(err.status || 500); 
  res.render('pages/error', { 
    message: err.message, 
    error: {} 
  }); 
}); 
```