
# WebUiToAdafruitMatrixLedDisplay

Esperimento per inviare il contenuto visuale di una pagina HTML a una matrice
LED 32×8 controllata da ESP32.

Il progetto ha due parti:

1. una pagina browser cattura l'area `<main>` con `html2canvas`;
2. l'immagine ridimensionata viene trasformata in una lista di valori RGBA;
3. i valori vengono inviati via HTTP POST all'ESP32;
4. il firmware ricostruisce i pixel e li disegna su una matrice
   Adafruit NeoMatrix.

L'obiettivo era mostrare sulla matrice il risultato CSS e HTML della pagina,
non soltanto colori inviati singolarmente. Il browser diventa quindi il motore
grafico e l'ESP32 il dispositivo di visualizzazione.

## Architettura

```mermaid
flowchart LR
    UI["Pagina HTML/CSS<br/>un elemento main"]
    H2C["html2canvas"]
    Canvas["Canvas 32x8"]
    RGBA["Stringa R,G,B,A..."]
    HTTP["HTTP POST /updateDisplayPixels"]
    ESP["ESP32"]
    Matrix["Adafruit NeoMatrix 32x8"]

    UI --> H2C
    H2C --> Canvas
    Canvas --> RGBA
    RGBA --> HTTP
    HTTP --> ESP
    ESP --> Matrix
```

## Stato del progetto

Il repository è una prova tecnica, non una libreria finita o un'applicazione
produttiva. Sono presenti numerosi commit `save`, un'evoluzione dai test JSON
verso una stringa RGBA, tentativi sulla memoria e prove sulle prestazioni.

Il codice attuale contiene una configurazione Wi-Fi segnaposto e un indirizzo
IP ESP32 fisso nella pagina. Prima di usarlo su hardware reale bisogna
sostituirli con valori locali e verificare la compatibilità delle librerie.

## Struttura

```text
.
├── index.html
├── esp32/
│   └── esp32.ino
├── tailwind.config.js
├── img/
│   ├── ipiaCesarePesenti.jpg
│   ├── Color Logo Animation.mp4
│   └── INTRO VIDEO WITH COLOUR SMOKE EFFECT __ Tutorial video link & Templates dawnload link In Description.mp4
└── README.md
```

### `index.html`

Contiene l'interfaccia browser e tutta la logica JavaScript inline.

L'area visibile principale ha:

- larghezza piena;
- rapporto d'aspetto `32/8`;
- posizione relativa;
- transizione CSS;
- un elemento `#child` largo `w-20`;
- sfondo rosso Tailwind.

Tailwind viene caricato dal CDN:

```text
https://cdn.tailwindcss.com
```

`html2canvas` viene caricato da:

```text
https://html2canvas.hertzen.com/dist/html2canvas.js
```

La pagina può quindi ottenere una rappresentazione raster dell'elemento
tramite JavaScript, senza una compilazione locale di Tailwind o del progetto.

Il nome di `tailwind.config.js` è presente nel repository ma il file attuale è
vuoto e Tailwind viene configurato esclusivamente dal CDN.

### `esp32/esp32.ino`

Contiene il server HTTP, la connessione Wi-Fi e il rendering sulla matrice
LED.

## Matrice e connessione

Nel firmware:

| Parametro | Valore |
| --- | --- |
| Pin NeoMatrix | 15 |
| Larghezza pannello | 32 pixel |
| Altezza pannello | 8 pixel |
| Luminosità | 10 |
| Server HTTP | Porta 80 |
| Modo matrice | `NEO_MATRIX_COLUMNS + NEO_MATRIX_ZIGZAG` |

La matrice viene dichiarata con:

```cpp
Adafruit_NeoMatrix(PANNELLO_WIDTH, PANNELLO_HEIGHT, 15,
                   NEO_MATRIX_COLUMNS + NEO_MATRIX_ZIGZAG)
```

Il progetto presuppone una matrice a 32 colonne e 8 righe collegata al GPIO 15.
La flag di disposizione può essere diversa da pannelli fisici con cablaggio o
orientamento diverso.

## Flusso browser

### 1. Configurazione dell'immagine

La pagina chiama subito:

```javascript
sendPixelsToEsp32();
```

La funzione acquisisce l'elemento `main`, lo clona e lo ridimensiona a
32×8 pixel prima del rendering.

### 2. Ridimensionamento dello stile

Il clone viene creato con:

```javascript
paramHtmlElement.cloneNode(true)
```

Poi viene impostato:

```text
larghezza: 32 px
altezza: 8 px
```

Una funzione ricorsiva scala gli attributi CSS espressi in pixel.

La scala viene calcolata dalla larghezza originale:

```javascript
const scale = paramWidth / paramHtmlElement.offsetWidth;
```

Tutti i valori CSS che contengono `px` vengono moltiplicati per la scala.
Successivamente la funzione viene chiamata ricorsivamente sui figli.

Questo ridimensionamento serve a far corrispondere il contenuto alla risoluzione
32×8 prima di usare `html2canvas`.

### 3. Cattura con html2canvas

Il clone viene aggiunto temporaneamente al DOM e viene catturato con:

```javascript
html2canvas(clonedHtmlElement)
```

Dopo il rendering il clone viene rimosso.

La funzione ottiene:

```javascript
canvas.getContext("2d").getImageData(0, 0, 32, 8).data
```

Il risultato è un `Uint8ClampedArray` contenente valori RGBA.

### 4. Conversione in stringa

L'applicazione converte l'array con:

```javascript
thisUint8ClampedArray.toString()
```

Il payload contiene quindi valori separati da virgole:

```text
255,0,0,255,255,0,0,255,...
```

Ogni gruppo da quattro valori rappresenta:

```text
rosso, verde, blu, alpha
```

Il valore Alpha non viene usato dal firmware attuale: vengono considerati
soltanto i primi tre valori di ogni pixel.

## Invio HTTP

La funzione browser invia il payload con:

```javascript
fetch(`http://${esp32Ip}/updateDisplayPixels`, {
  method: "POST",
  body: pixelColorArray
})
```

Non viene impostato esplicitamente `Content-Type`. Il browser potrebbe
assegnare un tipo predefinito al corpo stringa.

L'indirizzo attuale è:

```javascript
const esp32Ip = "192.168.194.3";
```

Il firmware deve trovarsi sulla stessa rete o essere raggiungibile dal browser
all'indirizzo configurato.

### Payload continuo

Dopo ogni risposta HTTP l'applicazione invoca di nuovo
`sendPixelsToEsp32()`. Questo crea un ciclo continuo:

```text
cattura
  -> POST
  -> attesa risposta
  -> nuova cattura
```

Non viene usato WebSocket o polling periodico separato.

## Firmware

### Connessione Wi-Fi

Il setup avvia:

```cpp
WiFi.begin("nomeWifi", "passwordWifi");
```

La riga attende `WL_CONNECTED` in un ciclo senza timeout.

Non usare le stringhe segnaposto con una rete reale finché non vengono
sostituite con credenziali valide. Non inserire password pubbliche in repository.

### Inizializzazione della matrice

Durante `setup()` il firmware:

1. avvia la porta seriale a 115200;
2. inizializza NeoMatrix;
3. spegne i pixel;
4. imposta luminosità 10;
5. si collega al Wi-Fi;
6. configura CORS;
7. registra le route HTTP;
8. avvia il server sulla porta 80.

La matrice viene aggiornata soltanto dopo aver ricevuto un intero payload.

### Route HTTP

Esistono due handler per `/updateDisplayPixels`:

| Metodo | Uso |
| --- | --- |
| `OPTIONS` | Risponde per il preflight CORS |
| `POST` | Riceve il corpo RGBA |

Gli header globali aggiungono:

```text
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type
```

Il server restituisce:

```text
Display updated in N ms
```

dopo aver elaborato il frame.

## Parsing dei pixel nel firmware

Il payload arriva in corpo HTTP, potenzialmente diviso in più frammenti
gestiti da `AsyncWebServerRequest`.

Il firmware mantiene:

```cpp
String completeHttpBodyString
```

Ogni parte viene letta e concatenata.

Quando `index + len == total` il firmware considera completo il body.

Prima del parsing aggiunge una virgola finale se manca.

### Parsing a virgole

Il firmware usa un array:

```cpp
String thisRGBAarray[4]
```

e un indice da 0 a 3.

Per ogni carattere:

- se non è una virgola, aggiunge il carattere alla parte RGBA corrente;
- alla quarta virgola di ogni pixel considera completo il gruppo;
- converte R, G e B con `toInt()`;
- ignora il quarto valore Alpha;
- chiama `drawPixel(x, y, pannello.Color(R, G, B))`;
- incrementa X;
- passa a Y dopo 32 pixel.

L'Alpha viene letto ma non viene applicato. La trasparenza non viene utilizzata:
il colore viene disegnato direttamente con R, G e B.

Il firmware mantiene le coordinate con:

```text
X da 0 a 31
Y da 0 a 7
```

Ogni 32 pixel incrementa Y e azzera X.

Alla fine:

```cpp
thisPannello.show();
completeHttpBodyString = "";
```

Il buffer viene svuotato e il successivo frame può essere ricevuto.

## Interazione pagina-matrice

Nella pagina il movimento del mouse aggiorna la posizione dell'elemento rosso:

```javascript
child.style.left = `${e.clientX - 16}px`
```

Il successivo ciclo cattura HTML/CSS e invia la nuova immagine.
Muovendo il rettangolo si ottiene un effetto grafico su 32×8 LED.

La pagina include due elementi video nel commento HTML, ma nel sorgente attuale
sono disabilitati. Sono asset non attivi:

- `Color Logo Animation.mp4`
- `INTRO VIDEO WITH COLOUR SMOKE EFFECT __ Tutorial video link & Templates dawnload link In Description.mp4`

L'immagine `ipiaCesarePesenti.jpg` non viene referenziata dal sorgente attuale.

## Misurazione delle prestazioni

La pagina mantiene un contatore `totalImagesSent` e misura i tempi a partire
da una data iniziale.

La formula visualizzata combina due unità temporali diverse:

- il tempo trascorso viene calcolato ogni 100 ms;
- `thisSecond` è il numero di intervalli da 100 ms;
- il valore viene presentato come `secondi`;
- vengono calcolate medie basate su quella unità.

L'output non è quindi una misurazione affidabile in secondi o immagini al
secondo senza una correzione. È utile come diagnosi, non come benchmark
preciso.

Il firmware registra:

```cpp
const int t1 = millis();
...
const int t2 = millis();
```

e restituisce il tempo del parsing e dell'aggiornamento.

### Evidenze storiche sulle prestazioni

La cronologia documenta molte prove:

- velocità iniziale troppo lenta;
- JSON Arduino pesante in memoria;
- `ArduinoJson` con errori di memoria;
- frammenti JSON incompleti;
- seriale a 4800 baud trovato come problema;
- bitrate corretto a 4800 per una fase del test;
- spostamento da JSON a una stringa RGBA;
- circa 34 ms indicati per una logica JavaScript più complessa;
- circa 11 ms attribuiti a una singola iterazione ArduinoJson;
- circa 21 ms indicati per la logica C++ finale;
- circa 2.x immagini al secondo nelle ultime misure di un commit.

Questi dati sono osservazioni storiche nei messaggi dei commit, non una
certificazione delle prestazioni attuali.

## Avvio

### Prerequisiti

- ESP32.
- Adafruit NeoMatrix o matrice compatibile.
- Libreria `Adafruit_NeoMatrix`.
- Libreria `Adafruit_NeoPixel`, dipendenza comune di NeoMatrix.
- Libreria `Adafruit_GFX`.
- Libreria `ESPAsyncWebServer`.
- Libreria AsyncTCP o versione compatibile.
- Browser desktop con accesso alla rete.
- Arduino IDE o PlatformIO.

Il repository non contiene un `platformio.ini`, un `library.json` o uno script
di installazione. Le librerie devono essere aggiunte manualmente nell'ambiente
Arduino/ESP32.

### Configurazione firmware

1. Aprire `esp32/esp32.ino`.
2. Sostituire:

```cpp
WiFi.begin("nomeWifi", "passwordWifi");
```

con SSID e password effettivi.

3. Verificare `PANNELLO_WIDTH`, `PANNELLO_HEIGHT`, pin e flag NeoMatrix.
4. Verificare l'alimentazione della matrice e la massa comune.
5. Compilare e caricare su ESP32.
6. Leggere dal monitor seriale l'indirizzo IP assegnato.
7. Configurare l'indirizzo in `index.html`.

### Configurazione browser

Modificare:

```javascript
const esp32Ip = "192.168.194.3";
```

con l'IP effettivo.

Aprire `index.html` da un server locale:

```bash
python3 -m http.server 5501
```

Poi aprire:

```text
http://localhost:5501/
```

Poiché il fetch è HTTP verso un indirizzo HTTP diverso dall'origine locale,
non è disponibile con chiamata HTTPS. La pagina deve essere servita da HTTP
nello stesso ambiente di rete.

In browser moderni, una pagina HTTPS non può chiamare un endpoint HTTP senza
Mixed Content Policy. Per test locali usare HTTP o una configurazione HTTPS
completa per entrambi i lati.

## Esperimento CORS

Il firmware permette richieste `OPTIONS` e aggiunge:

```text
Access-Control-Allow-Origin: *
```

Il browser viene quindi configurato per un server separato sull'ESP32.

Il progetto non usa credenziali o autenticazione.

In produzione si dovrebbe limitare l'origine consentita invece di usare `*`.

## Limiti attuali

- Il repository non usa un protocollo binario.
- Il payload è una stringa RGBA molto grande.
- Una matrice 32×8 contiene 1024 pixel RGBA, 4096 numeri separati da virgole.
- Il parsing usa `String` e concatenazione dinamica sul firmware.
- La memoria può frammentarsi durante aggiornamenti continui.
- Il payload può arrivare in più richieste HTTP; il buffer è globale.
- La gestione delle parti HTTP non azzera il buffer al termine dei casi di
  timeout o errore.
- Il client può inviare un nuovo frame mentre il precedente è ancora in
  elaborazione.
- Non esiste un ID o numero di sequenza del frame.
- L'ultimo frame completo ricevuto può sovrascrivere l'ordine dell'app.
- Alpha viene ricevuto ma ignorato.
- Il colore alpha non viene applicato sullo sfondo.
- Le dimensioni fisse 32×8 sono duplicate nel browser e nel firmware.
- Il browser usa un indirizzo IP hard-coded.
- Il firmware usa credenziali Wi-Fi hard-coded.
- Non esiste riconnessione Wi-Fi esplicita dopo una disconnessione.
- Il Wi-Fi attende in `setup()` senza timeout.
- Il server usa CORS permissivo `*`.
- Non esiste autenticazione o controllo di origine.
- Le richieste possono essere inviate da qualsiasi sito che raggiunga l'IP.
- Il parser non verifica il numero esatto di pixel.
- Valori fuori 0–255 possono essere convertiti o tagliati in modo inconsistente.
- Payload incompleti possono produrre coordinate errate.
- Non viene validato `getImageData()` se il canvas è vuoto.
- Il clone viene aggiunto al DOM a ogni frame.
- `html2canvas` può essere costoso dal punto di vista CPU.
- Il browser non limita il frame rate in base al tempo effettivo.
- La misurazione FPS nel JavaScript è incorretta nelle unità.
- Il refresh continua finché il browser riceve una risposta positiva.
- Il browser non gestisce in modo esplicito errori `fetch`.
- Un errore di rete interrompe il ciclo senza riprovare.
- Non è presente un pulsante di avvio o arresto.
- Non è presente un'interfaccia per cambiare IP.
- Il CDN Tailwind e il CDN html2canvas richiedono rete.
- I video inclusi nel repository non sono attivati nel codice attuale.
- Non sono presenti test automatici.
- Il progetto non ha un file di dipendenze Arduino.
- `tailwind.config.js` è vuoto.

Questi limiti derivano dal tentativo rapido di collegare una pagina web alla
matrice; il sistema va considerato un prototipo da laboratorio.

## Cronologia Git

La repository contiene 160 commit. La maggior parte dei cambiamenti è concentrata
tra febbraio e marzo 2025.

La cronologia mostra tre fasi principali:

1. primi tentativi con Arduino e JSON;
2. passaggio a ESP32 dopo problemi di memoria e compatibilità;
3. sostituzione di JSON con una stringa RGBA più semplice.

Durante i primi tentativi sono stati registrati:

- errori `deserializeJson`;
- `InvalidInput`;
- `IncompleteInput`;
- `NoMemory`;
- JSON incompleti o array parziali;
- problemi con `drawPixel`;
- memoria insufficiente con NeoMatrix;
- test con seriale a velocità diverse;
- tentativi di ridurre il display e la memoria;
- migrazione da Arduino a ESP32.

I commit successivi documentano ottimizzazione JavaScript, riduzione dei dati,
invii HTTP, CORS e un'ultima fase con circa 21 ms dichiarati per la logica C++
e circa 2.x immagini al secondo.

Come per tutte le cronologie sperimentali, i commit `save` sono checkpoint del
giorno di lavoro e non equivalgono a release testate.

## Miglioramenti possibili

- usare un payload binario di 3 byte per pixel;
- inviare un buffer RGB senza testo;
- usare WebSocket invece di HTTP continuo;
- comprimere i dati;
- limitare il frame rate in modo reale;
- implementare sequenza e riconoscimento dell'ultimo frame;
- validare lunghezza e intervallo dei valori;
- gestire trasparenza correttamente;
- usare una struttura dati RGB decodificata solo una volta;
- allocare buffer in modo controllato;
- aggiungere riavvio Wi-Fi;
- aggiungere timeout al Wi-Fi;
- configurare IP e credenziali esternamente;
- usare endpoint HTTPS/WSS;
- restringere CORS;
- aggiungere autenticazione;
- localizzare le librerie invece di usare CDN;
- aggiungere un manifest delle dipendenze PlatformIO;
- aggiungere test browser e test HTTP;
- simulare il pannello a 32×8;
- correggere la misurazione FPS;
- aggiungere pulsanti avvio, pausa e configurazione;
- supportare orientamento e dimensioni pannello configurabili;
- usare alpha compositing se necessario.
