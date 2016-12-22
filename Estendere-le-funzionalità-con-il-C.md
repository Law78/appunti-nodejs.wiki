### Invocare funzioni C++

Sebbene questo argomento non è rilevante per poter utilizzare NodeJS, ho voluto scrivere due righe sull'argomento a mò di memoria personale e curiosità. 
Il codice Javascript che scrivo, NodeJS lo "invia" all'engine V8 (scritto in C++) che a sua volta lo trasforma in codice macchina utilizzabile sul processore che sto usando. E' possibile scrivere le proprie funzioni C++ che estendono V8 e mapparle per essere usate anche in Javascript, e quindi implementare nuove funzionalità esposte da NodeJS! That's cool!


E' possibile scrivere funzioni e oggetti in C++ e invocarli da Javascript tramite gli Addons.
Vediamo come mappare una funzione e i suoi argomenti passati da Javascript e il valore di ritorno passato da C++. Prima di tutto devo installare globalmente node-gyp globalmente, creo un file .cc e creo il file binding.gyp. Quello che stiamo per fare è equivalente a questo codice Javascript:

```
exports.greetings = function(arg1, arg2) { return arg1+arg2; };
```

Per fare il build del progetto abbiamo bisogno di un file di configurazione per node-gyp (precedentemente installato globalmente). Il file sorgente cc lo andiamo a creare in una cartella src.

```
//binding.gyp
{
  "targets": [
    {
      "target_name": "addon",
      "sources": [ "src/test.cc" ]
    }
  ]
}

```

Scriviamo un piccolo codice in C:

```c
#include <node.h>
#include <stdio.h>

namespace piccolotest{

  void stampa(){
    printf("Eccomi\n");
  }
  
  int init() {
    printf("Ciao\n");
    stampa();
    return 1;
  }

  NODE_MODULE(piccolotest, init)

}
```

Ora mi basta un file Javascript per eseguire il codice C++ (in verità C):

```
const addon = require('./build/Release/addon');

addon;
```

Ora creiamo un altro file di configurazione (volendo posso usare lo stesso e aggiungere più sources all'interno dell'array):

```
//binding.gyp
{
  "targets": [
    {
      "target_name": "addon",
      "sources": [ "src/greetings.cc" ]
    }
  ]
}
```

Vediamo come definire un metodo ad un oggetto che utilizzero all'interno di Javascript con la sintassi V8.
Per definire un metodo la signature sarà del tipo:

```
void Method(const v8::FunctionCallbackInfo<v8::Value>& args) 
```

mentre il bind di questo metodo in Javascript avviene con questa riga di codice:

```
NODE_SET_METHOD(target, "metodo", Method);
```

Creo il file greetings.cc

```cpp
// greetings.cc
#include <node.h>

namespace greetings {

using v8::Exception;
using v8::FunctionCallbackInfo;
using v8::Isolate;
using v8::Local;
using v8::Object;
using v8::String;
using v8::Value;

void Greetings(const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();

  // Controllo il numero di argomenti passati
  if (args.Length() < 2) {
    // Throw an Error that is passed back to JavaScript
    isolate->ThrowException(Exception::TypeError(
        String::NewFromUtf8(isolate, "Wrong number of arguments")));
    return;
  }

  // Controllo il tipo degli argomenti
  if (!args[0]->IsString() || !args[1]->IsString()) {
    isolate->ThrowException(Exception::TypeError(
        String::NewFromUtf8(isolate, "Wrong arguments")));
    return;
  }

  Local<String> concatena = String::Concat(args[0]->ToString(isolate), args[1]->ToString(isolate));
  args.GetReturnValue().Set(concatena);
}

void Init(Local<Object> exports) {
  NODE_SET_METHOD(exports, "greetings", Greetings);
}

NODE_MODULE(addon, Init)

} 
```

Lancio i comandi:

```bash
node-gyp configure
node-gyp build
```

ed il file greetings.js:

```js
const addon = require('./build/Release/addon');

console.log(addon.greetings("hello","world"));
```

e con node greetings.js ottengo: "helloworld" :D

*Sezione in lavorazione*


https://nodejs.org/api/addons.html

### Compilare V8

Passo veloce: brew install v8

Passi standard:
I passi che seguono servono per compilare V8 su MacOS Sierra, ed è una continuazione della sessione precedente.
Prima di tutto ho clonato il repo di V8: git clone https://chromium.googlesource.com/v8/v8
Poi ho installato [depot_tools](http://dev.chromium.org/developers/how-tos/depottools) per gclient: git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
rendendolo disponibile nel PATH, nel mio caso zsh: vim ~/.zshrc e ho inserito:
export PATH=~/Documents/NodeJS/depot_tools:"$PATH"
Poi dalla cartella immediatamente superiore a v8 (del primo step) ho fatto: gclient config https://chromium.googlesource.com/v8/v8
Poi entro nella cartella v8 e scrivo: gclient sync
ed infine faccio: make native

Come compilare la shell.cc di sample e avere un REPL javascript:

"clang++ -std=c++11 -I. -Iinclude samples/shell.cc -o samples/shell out/native/*.a"
"cp out/native/*.bin samples/" 
"./samples/shell"

a questo punto ho la mia shell dove posso scrivere codice Javascript e utilizzare anche funzioni non Javascript come print, definita in shell.cc oppure definire una mia funzione in 3 semplici passi, la dichiaro, la lego al contesto e la scrivo ;)

```
void Ciaone(const v8::FunctionCallbackInfo<v8::Value>& args);

...

global->Set(
      v8::String::NewFromUtf8(isolate, "ciaone", v8::NewStringType::kNormal)
          .ToLocalChecked(),
      v8::FunctionTemplate::New(isolate, Ciaone));
      
...

void Ciaone(const v8::FunctionCallbackInfo<v8::Value>& args) {
  printf("Ciaone!!!");
  printf("\n");
  fflush(stdout);
}
```

e ora in shell posso scrivere ciaone() ^^

