<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:153A21,100:21153A&text=Lilou&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=Android%20TV%20Tools&descAlignY=58" width="100%" alt="Lilou Android TV Tools" />

<p>Collega, pulisci (Turbo), installa, personalizza e ripristina Android TV e TV box, con un'interfaccia grafica semplice e senza dover usare la riga di comando.</p>

<img src="https://img.shields.io/badge/Windows-Setup.exe-153A21?style=for-the-badge&logo=windows&logoColor=white&labelColor=1E1E2E" alt="Windows" />
<img src="https://img.shields.io/badge/macOS-Intel-21153A?style=for-the-badge&logo=apple&logoColor=white&labelColor=1E1E2E" alt="macOS" />
<img src="https://img.shields.io/badge/C%23-linguaggio-3A2115?style=for-the-badge&logo=csharp&logoColor=white&labelColor=1E1E2E" alt="C#" />
<img src="https://img.shields.io/badge/.NET-runtime-312620?style=for-the-badge&logo=dotnet&logoColor=white&labelColor=1E1E2E" alt=".NET" />
<img src="https://img.shields.io/badge/Avalonia-UI-262031?style=for-the-badge&labelColor=1E1E2E" alt="Avalonia" />
<!-- lilou:version:start --><img src="https://img.shields.io/badge/versione-v0.8.4-153A21?style=for-the-badge&logo=github&logoColor=white&labelColor=1E1E2E" alt="versione v0.8.4" /><!-- lilou:version:end -->

</div>

## <img src="https://api.iconify.design/solar/download-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Download

Scarica l'installer dalla pagina **[Releases](https://github.com/Cyberbreach/lilou-android-tv-tools/releases)**:

- **Windows**: `Lilou-Setup.exe`
- **macOS** (Intel): `Lilou-Atv-tools.dmg`

adb, fastboot e .NET sono già inclusi, quindi non serve installare nulla a parte. Gli aggiornamenti successivi arrivano direttamente dal software: vai in **Info su Lilou → Controlla aggiornamenti**.

## <img src="https://api.iconify.design/solar/star-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Funzionalità

- **Collegamento**: connessione al dispositivo tramite adb e fastboot.
- **Turbo**: pulizia delle app inutili e riduzione delle animazioni per rendere la TV più scattante.
- **App**: disattivazione, riattivazione e disinstallazione singole o in blocco, con pulsante "Sospetti inutili" per pre-selezionare il bloatware tipico. Ogni app mostra una nota di sicurezza che segnala i componenti importanti (da non toccare) e quelli delicati.
- **Installazione**: installazione di APK, incluso Lilou Home.
- **Personalizzazione**: temi, sfondi e velo nero regolabile sullo sfondo.
- **Tasti del telecomando**: riassegnazione dei tasti extra (app, colorati, multimediali) all'app che preferisci, con rilevamento automatico del tasto premuto.
- **Privacy e rete**: impostazioni dedicate alla privacy e alla rete.
- **Recupero e firmware**: strumenti di ripristino per dispositivi in difficoltà.

## <img src="https://api.iconify.design/solar/map-arrow-right-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Launcher alternativo

Lilou cambia il launcher di Home in base al modello di TV o Fire TV:

- **Google TV / Android 10+**: Projectivy Launcher, scaricato e attivato con un clic (ruolo Home e accessibilità).
- **Android TV classico**: impostazione della Home tramite adb.
- **Fire OS 5/6**: launcher compatibile (FiredTV) più il manager Home Launcher Hijack. Il tool installa e configura tutto, compresa l'accessibilità. Resta un solo passo a schermo: scegliere FiredTV dentro Launcher Hijack.

## <img src="https://api.iconify.design/solar/info-circle-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Requisiti e compatibilità

- **Lilou Home** richiede Android 7 o superiore. Su TV più vecchie l'opzione viene disattivata automaticamente, con un avviso che indica l'alternativa.
- Su **Fire Stick molto datati** (Android 5/6) il cambio launcher non è possibile per via degli APK troppo recenti. È comunque possibile usare debloat e Turbo.
- Su Fire OS 5 le app installate di lato (sideload) non compaiono nella home Amazon: si trovano in **Impostazioni → Applicazioni**.

## <img src="https://api.iconify.design/solar/code-square-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Stack tecnologico

<img src="https://skillicons.dev/icons?i=cs,dotnet,github,windows,apple,androidstudio&theme=dark" />

<!-- lilou:changelog:start -->
## <img src="https://api.iconify.design/solar/history-bold-duotone.svg?color=%23153A21" width="26" align="top" alt="" /> Novità

### v0.8.4 &nbsp;<img src="https://img.shields.io/badge/ultima-153A21?style=flat-square" alt="ultima" />
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.8.4 - Accessibilita Launcher Hijack attivata davvero

- Il "manager Home" ora abilita il servizio di accessibilita col nome ESATTO (`com.baronkiko.launcherhijack/.AccServ`). Prima il rilevamento automatico sbagliava componente e Launcher Hijack restava spento ("Accessibility Service Disabled"). Ora "Home pulita Fire (un clic)" configura tutto, accessibilita compresa.
- Resta solo la scelta del launcher (FiredTV) dentro Launcher Hijack, a schermo.

Include 0.8.3 (Home pulita Fire in un clic), 0.8.2 (debloat affidabile Fire OS 5), 0.8.1, 0.8.0.

### v0.8.3
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.8.3 - Home pulita Fire in un clic (niente APK da cercare)

- Nuovo pulsante **"Home pulita Fire (un clic)"** nella sezione Launcher alternativo: scarica e installa da solo un launcher pulito (FiredTV) **e** il manager **Launcher Hijack** (BaronKiko V403), concede i permessi (overlay, log, esenzione risparmio energetico) e **abilita l'accessibilita** via adb. Non devi piu procurarti nessun APK.
- Resta un unico passo a schermo sul Fire: aprire Launcher Hijack e scegliere FiredTV come destinazione. Da li il tasto Home apre FiredTV al posto della home Amazon (niente pubblicita/righe sponsorizzate).
- Include 0.8.2 (debloat affidabile su Fire OS 5 + report che elenca le app non riuscite), 0.8.1 e 0.8.0.

Nota: su Fire OS 5 non esiste un comando adb per impostare la Home, per questo serve il manager ad accessibilita. E il metodo che usa la community sui Fire datati.

### v0.8.2
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.8.2 - Debloat affidabile su Fire OS 5 + report che dice la verita

- **Disattivazione piu robusta** sui Fire datati (Fire OS 5/6, API 22): prova piu comandi (`pm disable-user`, `pm hide`) e **verifica lo stato reale** del pacchetto invece di fidarsi del testo della risposta. Prima su alcuni Fire risultavano "0 app disattivate" anche quando c'era altro da fare.
- **Il report ora elenca le app NON riuscite** con la risposta esatta del dispositivo, cosi si capisce subito il motivo (app protetta, permesso negato, ecc.).
- Nota: su Fire OS 5 le app installate di lato (sideload) non compaiono sulla home di Amazon: e normale, si trovano in Impostazioni > Applicazioni. Per questo serve il manager Home per raggiungerle.

Include 0.8.1 (stop al tentativo di Lilou Home su Android < 7) e il metodo manager Home 0.8.0.

<details>
<summary><b>Versioni precedenti</b> (7)</summary>

### v0.8.1
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.8.1 - Fix Fire OS vecchi (niente piu errore)

Correzione al problema sui Fire datati (Fire OS 5/6, Android < 7):
- Il tool ora **controlla la versione di Android** durante l'analisi. Se la TV e troppo vecchia per Lilou Home (serve Android 7+), **disattiva da sola** l'opzione "Installa Lilou Home" invece di ritentare e mostrare l'errore rosso "l'APK richiede una versione piu recente".
- Compare un avviso chiaro che ti manda a "Launcher alternativo": installa un launcher compatibile (FiredTV) e poi il "manager Home" (Launcher Hijack / Launcher Manager Mini).
- Debloat e "Rendi veloce" (spegnimento app inutili + animazioni) funzionano comunque su questi Fire e li rendono subito piu scattanti.

Include il metodo manager Home della 0.8.0 e tutto il resto.

### v0.8.0
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.8.0 - Cambio Home anche su Fire vecchi (metodo manager)

- Nuovo "manager Home" per i Fire dove nessun launcher moderno si installa o diventa Home (Fire OS 5/6): installa un'app manager (Launcher Hijack, Launcher Manager Mini) che dirotta il tasto Home verso il launcher scelto. Il tool la installa, concede i permessi (SYSTEM_ALERT_WINDOW, READ_LOGS, esenzione risparmio energetico) e abilita da solo il suo servizio di accessibilita. Ultimo passo a schermo: scegliere il launcher nel manager.
- Aggiunto FiredTV Launcher (open-source, scaricabile) come launcher compatibile coi Fire datati.

Riepilogo metodi launcher per modello: Google TV / Android 10+ -> Projectivy a un clic (ruolo HOME + accessibilita). Android TV classico -> set-home. Fire OS 5/6 -> launcher compatibile + manager Home. Include 0.7.0 e precedenti.

### v0.7.0
<sub>29 ott 2026</sub>

##### Lilou Android TV Tools 0.7.0 - Cambio launcher su Fire TV (metodo community)

- Attivazione launcher col metodo dei cleaner Fire: oltre a set-home-activity, usa "cmd role add-role-holder HOME" e abilita il servizio di accessibilita del launcher + overlay. Cosi un launcher alternativo diventa Home anche su Fire OS, dove il launcher Amazon e protetto e non si puo disattivare.
- "Scarica e installa (Fire TV)": scarica Projectivy Launcher da GitHub e lo installa+attiva a un clic (richiede Android 7+ sulla TV). Per Wolf/AT4K resta "Installa da APK".
- Tutto con verifica + rollback automatico.

Su Fire stick molto vecchi (Android 5/6) il cambio launcher resta impossibile (APK troppo recenti): li solo debloat.
Include 0.6.0 (profilo Fire TV Stick, fix -g) e precedenti.

### v0.6.0
<sub>28 ott 2026</sub>

Supporto Fire TV: fix install -g, profilo Fire TV Stick, launcher alternativo

### v0.5.0
<sub>23 ott 2026</sub>

##### Lilou Android TV Tools 0.5.0 - Tasti del telecomando

Nuovo modulo "Tasti telecomando": riassegna i pulsanti "extra" del telecomando (tasti app come Netflix/YouTube, colorati, multimediali) all'app che vuoi.
- "Scopri tasto": premi un pulsante e il tool ti dice cosa manda.
- Assegna un tasto noto (o il keycode scoperto) a un'app installata: es. il tasto rosso apre la tua IPTV.
- Elenco delle riassegnazioni attive, con rimozione.

Come funziona: usa il servizio di accessibilita gia presente in Lilou Home, abilitato in automatico via adb (senza root, senza ricompilare nulla). Funziona per i pulsanti che arrivano alle app; i tasti base (Home, Indietro, OK, frecce, Volume) restano gestiti dal sistema e non sono rimappabili senza root.

Include tutto da 0.4.0 (note sicurezza app, velo nero sfondo, modulo Video) e dalle 0.2.x-0.3.x.

### v0.4.0
<sub>23 ott 2026</sub>

##### Lilou Android TV Tools 0.4.0 - 3 novita richieste

###### 1) Note di sicurezza su ogni app
Nel modulo App, ogni app ora mostra una nota chiara: se e un componente importante (NON TOCCARE), delicata (es. Bluetooth, tuner, DRM, WebView), superflua o una normale app installata. La stessa nota compare nelle conferme di disattivazione/disinstallazione, cosi sai subito se spegnendola si ferma qualcosa di importante.

###### 2) Velo nero regolabile sullo sfondo
In Aspetto, uno slider "Velo nero sopra lo sfondo" (0-100%): un velo scuro regolabile sopra l'immagine, cosi le app e i testi restano ben leggibili anche con sfondi chiari.

###### 3) Nuovo modulo Video & immagine
Profili pronti Cinema / Sport / Gioco / Standard, piu regolazioni sicure via rete: attiva HDR (HDR10/HLG/Dolby Vision), cadenza/frequenza (24p cinema, 60 Hz fissi, adattivo), temperatura colore (caldo-freddo), luminosita. Nitidezza, retroilluminazione, contrasto e MEMC vivono nel chip OEM: un pulsante apre direttamente il menu immagine della TV.

Include tutto da 0.3.x (pulizia app in blocco, attivazione sicura Lilou Home su Google TV, Turbo immediato) e 0.2.x.

### v0.3.2
<sub>23 ott 2026</sub>

##### Lilou Android TV Tools 0.3.2 - Pulizia app in blocco

Nel modulo App ora puoi fare pulizia come si deve, senza andare una per una:
- Spunta ogni app e usa le azioni in blocco: Disattiva, Riattiva, Disinstalla le selezionate in un colpo.
- Pulsante "Sospetti inutili": pre-seleziona il bloat tipico davvero inutile (operatori/broadcaster esteri come M6, TF1, Canal, demo, giochi preinstallati, promo del produttore). Tu rivedi, togli quello che vuoi tenere e applichi.
- "Tutte / Nessuna" e contatore delle selezionate.
- I componenti di sistema critici (launcher, Home, servizi) restano sempre protetti: vengono saltati in automatico.

Include tutto da 0.3.0-0.3.1 (attivazione sicura di Lilou Home su Google TV, Turbo con animazioni spente e pulizia finale) e 0.2.8-0.2.9.

</details>

<!-- lilou:changelog:end -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:21153A,100:153A21&section=footer" width="100%" alt="" />

Realizzato da **Kurosaki**

</div>
