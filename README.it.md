# KiwiLine

[English](README.md) · **Italiano**

Browser per Android con schede impilate, nero puro ed estensioni di Firefox. È in italiano e in inglese, usa il motore di Mozilla e si aggiorna da solo.

**[Scarica l'ultima versione](https://github.com/ShinjixDev/KiwiLine/releases/latest)** · Android 10 o successivo, telefoni arm64

| Pagina iniziale | Schede impilate | Siti scuri |
|:---:|:---:|:---:|
| <img src="immagini/pagina-iniziale.png" width="250" alt="Pagina iniziale con i preferiti"> | <img src="immagini/schede.png" width="250" alt="Schede aperte una sopra l'altra"> | <img src="immagini/sito-scuro.png" width="250" alt="Una pagina di Wikipedia scurita"> |

| Video sulla TV | Menu | Impostazioni |
|:---:|:---:|:---:|
| <img src="immagini/tv.png" width="250" alt="Striscia con i comandi durante la trasmissione"> | <img src="immagini/menu.png" width="250" alt="Menu di KiwiLine"> | <img src="immagini/impostazioni.png" width="250" alt="Impostazioni di KiwiLine"> |

- [Cosa sa fare](#cosa-sa-fare)
- [Installare](#installare)
- [Primi passi](#primi-passi)
- [Privacy](#privacy)
- [Aggiornamenti e sicurezza](#aggiornamenti-e-sicurezza)
- [Limiti noti](#limiti-noti)
- [Domande frequenti](#domande-frequenti)
- [Componenti di terze parti](#componenti-di-terze-parti)

## Cosa sa fare

### Schede e pagina iniziale
- Schede impilate a tutta larghezza, una sopra l'altra: si chiudono scorrendo di lato e si possono riaprire.
- Schede private, che non finiscono nella cronologia e non vengono salvate.
- Preferiti nella pagina iniziale, da riordinare tenendo premuto e trascinando. In alternativa si può scegliere un sito come pagina iniziale.
- Barra in basso, a portata di pollice, con suggerimenti mentre scrivi.
- Ricarica trascinando la pagina verso il basso.
- Ricerca con Google, DuckDuckGo, Bing, Brave Search o Startpage.

### Preferiti protetti
- Un elenco separato che si apre solo con l'impronta, il volto (se Android lo ritiene sicuro) o il PIN del telefono.
- I siti si aprono in schede private e non compaiono in cronologia, suggerimenti o schede salvate.
- Si bloccano da soli quando cambi app, vai alla schermata Home o spegni lo schermo. Le schede protette spariscono e tornano dopo lo sblocco.
- Il contenuto non si vede tra le app recenti e negli screenshot.

### Popup, annunci ed estensioni
- Blocca in silenzio i popup verso altri siti e i rimandi ad altre app, anche quando sfruttano un tocco vero. Se un sito ne ha bisogno, si consentono solo lì.
- uBlock Origin si installa dal menu e funziona anche nelle schede private.
- Si possono aggiungere le altre estensioni di Firefox per Android.
- Scegli tu quali app possono aprire i propri link: all'inizio YouTube, YouTube Music e Google Maps.

### Lettura
- Siti scuri: scurisce anche le pagine che hanno solo il tema chiaro, con un interruttore per ogni sito.
- Traduttore che lavora sul telefono, senza inviare la pagina a nessuno.
- Dimensione del testo, zoom anche sui siti che lo impediscono, ricerca nella pagina e versione desktop.

### Video sulla TV
- Trasmette a Chromecast e alle TV compatibili, dal pulsante presente nel lettore del sito.
- Una striscia sopra la barra mostra titolo e avanzamento, con pausa e chiusura. Resta anche se cambi pagina.

### Il resto
- Password salvate e compilate dal gestore scelto in Android.
- Download con conferma, cartella a scelta e avanzamento nelle notifiche.
- Se togli KiwiLine dalle app recenti, le schede private si chiudono. Un download già confermato può finire.
- Permessi per ogni sito: posizione, fotocamera, microfono, notifiche e dispositivi della rete locale.
- Ritorno dall'app CieID nella stessa scheda, per gli accessi con la Carta d'Identità Elettronica.

## Installare

1. Dal telefono apri l'[ultima versione](https://github.com/ShinjixDev/KiwiLine/releases/latest) e scarica il file che finisce con `-arm64.apk`.
2. Apri il file. La prima volta Android chiede di consentire l'installazione di app da quella fonte.
3. Conferma l'installazione.

Quasi tutti i telefoni recenti sono arm64. Se Android dice che l'app non è compatibile, il telefono non lo è.

## Primi passi

| Per | Fai così |
|---|---|
| Bloccare gli annunci | Menu ⋮ > Estensioni > Installa uBlock Origin |
| Usarlo per tutti i link | Impostazioni > Browser predefinito |
| Aggiungere un preferito | Menu ⋮ > Aggiungi ai preferiti |
| Proteggere un preferito | Menu ⋮ > Aggiungi ai preferiti protetti (serve un blocco schermo) |
| Aprire una scheda privata | Menu ⋮ > Nuova scheda privata |
| Far funzionare un sito che usa popup | Menu ⋮ > Consenti popup su quel sito |
| Rivedere un sito con i suoi colori | Menu ⋮ > togli la spunta a Sito scuro |
| Tradurre una pagina | Menu ⋮ > Traduci pagina |
| Guardare un video sulla TV | Tocca l'icona di trasmissione nel lettore, con telefono e TV sulla stessa rete Wi-Fi |

## Privacy

- Cronologia, preferiti e schede restano sul telefono. KiwiLine non ha account né sincronizzazione e non li include nei backup di Android.
- L'elenco dei preferiti protetti è cifrato con una chiave custodita da Android. Se togli il blocco schermo del telefono, l'elenco non si può recuperare.
- La traduzione avviene sul telefono: da internet si scaricano solo le lingue.
- Il controllo degli aggiornamenti legge un file da GitHub una volta al giorno, senza inviare dati tuoi. Si può spegnere.
- Nelle impostazioni si possono attivare la protezione antitracciamento rigorosa e la modalità Solo HTTPS.

Come con ogni browser, i siti che visiti, il motore di ricerca e le estensioni che installi seguono le loro regole. La trasmissione alla TV usa i servizi di Google.

## Aggiornamenti e sicurezza

KiwiLine cerca una nuova versione una volta al giorno e chiede sempre conferma prima di installarla. I tuoi dati e le schede normali restano; quelle private si chiudono.

Ogni giorno un controllo automatico verifica se Mozilla ha pubblicato un motore nuovo. In quel caso KiwiLine viene compilato, provato, firmato e pubblicato qui, così le correzioni di sicurezza arrivano presto.

Prima di installare un aggiornamento, l'app controlla che il file scaricato corrisponda a quello pubblicato. Android accetta poi solo un file con la stessa firma. Questa è l'impronta SHA-256 del certificato:

```
01d74b14fa119d94da336ab5365dc51ed9aa1eaf89f98d392557d3e4fc440ded
```

Per controllarla da un computer con gli strumenti di Android:

```
apksigner verify --print-certs KiwiLine-<versione>-arm64.apk
```

## Limiti noti

- Le notifiche dei siti arrivano solo mentre KiwiLine è in esecuzione.
- L'icona di trasmissione dipende dal sito: se il lettore la mostra solo a Chrome, qui non compare.
- Durante la trasmissione i tasti volume del telefono non regolano la TV.
- I riquadri di altri siti dentro una pagina possono restare chiari anche con Sito scuro attivo.
- La sezione protetta non si blocca se, a schermo diviso, passi all'altra app.
- Dei siti protetti restano visibili i file che scarichi e le loro notifiche. La rete e il tuo operatore possono vedere a quali siti ti colleghi, come con ogni browser.

## Domande frequenti

**Perché non è sul Play Store?**
Per ora KiwiLine si distribuisce solo da questa pagina.

**Perché in Android compare `dev.pila.browser`?**
È il nome interno, rimasto da quando l'app si chiamava Pila. Cambiarlo impedirebbe gli aggiornamenti.

**Un sito non funziona, cosa provo?**
Nell'ordine: consenti i popup per quel sito, togli Sito scuro, disattiva uBlock Origin. Se il problema resta, [segnalalo](https://github.com/ShinjixDev/KiwiLine/issues) indicando il sito, la versione di KiwiLine e quella di Android.

**Come cambio la lingua?**
KiwiLine segue la lingua di Android: italiano se il telefono è in italiano, altrimenti inglese. Da Android 13 si può scegliere anche solo per KiwiLine, nelle impostazioni di Android alla voce delle lingue delle app.

**Dov'è il codice sorgente?**
Il codice di KiwiLine non è pubblico: qui ci sono solo gli APK.

## Componenti di terze parti

- [GeckoView](https://mozilla.github.io/geckoview/) di Mozilla, con licenza [MPL 2.0](https://www.mozilla.org/MPL/2.0/). I sorgenti non sono modificati; durante la compilazione vengono tolti i messaggi di dettaglio, che scriverebbero nel registro di Android gli indirizzi aperti. Il codice sorgente è su [github.com/mozilla-firefox/firefox](https://github.com/mozilla-firefox/firefox).
- [Dark Reader](https://github.com/darkreader/darkreader), non modificato, con licenza MIT, © Dark Reader Ltd.
- Librerie AndroidX, con licenza [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- Google Play services, per la trasmissione alla TV.

uBlock Origin non è incluso: viene scaricato dal sito delle estensioni di Mozilla solo se scegli di installarlo.

Nelle schermate: testi di Wikipedia, con licenza [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.it), e locandina di Big Buck Bunny, © Blender Foundation, con licenza [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/deed.it).

KiwiLine è un progetto indipendente, non collegato a Mozilla, Google, Dark Reader o uBlock Origin. I marchi citati appartengono ai rispettivi proprietari.
