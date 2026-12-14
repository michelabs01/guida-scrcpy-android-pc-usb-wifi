# 📱 Scrcpy Lab: Controllare Android dal PC (USB e Wi-Fi)

Guida pratica e completa per installare, configurare e utilizzare **Scrcpy** (*Screen Copy*) su **Linux, Windows e macOS**, includendo la configurazione passo-passo per il mirroring interattivo tramite cavo **USB** e rete **Wi-Fi (Hotspot/Router)**, scorciatoie da terminale e risoluzione dei problemi reali.

*(Nota: Scrcpy è progettato esclusivamente per dispositivi **Android**. Per controllare un iPhone/iOS da PC sono necessari strumenti alternativi basati su AirPlay).*

---

## 🏗️ Schema dell'Architettura

```text
+-----------------------------------+              +-----------------------------------+

|        DISPOSITIVO ANDROID        |              |         LAPTOP / DESKTOP          |
|                                   |              |     (Linux / Windows / macOS)     |
|  [Opzioni Sviluppatore]           |   Cavo USB   |                                   |
|         └── Debug USB (ON)        |<============>|  [Client Scrcpy + ADB]            |
|                                   |   (O Rete    |     ├── Finestra Video (SDL2)     |
|  [Server Scrcpy temporaneo]       |   Wi-Fi /    |     ├── Input Mouse & Tastiera    |
|   (Eseguito in RAM, zero app)     |   TCP:5555)  |     └── Scambio File & Clipboard  |
+-----------------------------------+              +-----------------------------------+
```

---

## ✨ Perché usare Scrcpy? (Vantaggi Principali)

| Caratteristica | Dettaglio Tecnico & Pratico |
| :--- | :--- |
| **Latenza Bassissima** | Risposta ai comandi tra **35 ms e 70 ms**, ideale per scrivere veloce e navigare senza ritardi. |
| **Zero App sul Telefono** | Non installa nulla sullo smartphone e non richiede permessi di **root**. |
| **Controllo Bidirezionale** | Usa mouse, touchpad e tastiera fisica del PC per controllare il telefono. |
| **Trasferimento File & Testo** | Copia/incolla condiviso tra PC e telefono; trascina file nella finestra per inviarli al dispositivo. |
| **Risparmio Batteria** | Permette di spegnere fisicamente lo schermo del telefono mentre lo si usa dal PC. |
| **100% Gratuito e Open-Source** | Nessuna pubblicità, nessuna filigrana (watermark) e nessun limite di tempo. |
---

## 📋 Prerequisiti sul Telefono Android

Prima di collegare il dispositivo al computer, prepara lo smartphone:

1. Vai su **Impostazioni** > **Informazioni sul telefono** (o *Info dispositivo*).
2. Tocca **7 volte** consecutive sulla voce **Numero build** finché non compare il messaggio *"Ora sei uno sviluppatore"*. *(Se hai già la voce Opzioni sviluppatore nel menu, salta questo passaggio).*
3. Vai su **Impostazioni** > **Sistema** (o *Impostazioni aggiuntive*) > **Opzioni sviluppatore**.
4. Attiva l'interruttore **Debug USB**.
5. *(Solo per Xiaomi / Redmi / POCO)*: Attiva anche **Debug USB (Impostazioni di sicurezza)** subito sotto, altrimenti i clic del mouse verranno bloccati.

---

## 💻 Step 1: Installazione sul Computer

### 🐧 Linux (Ubuntu / Debian)
Su distribuzioni come Ubuntu 20.04/22.04/24.04 è consigliato installare la versione aggiornata tramite **Snap**:

```bash
sudo apt update
sudo snap install scrcpy
```

Per evitare avvisi sui permessi USB di Snap, abilita subito le interfacce necessarie:

```bash
sudo snap connect scrcpy:raw-usb
sudo snap connect scrcpy:joystick
```

### 🪟 Windows (10 / 11)
Il modo più veloce per installare Scrcpy (incluso ADB) è tramite il gestore pacchetti ufficiale **Winget** da PowerShell o Prompt dei Comandi:

```powershell
winget install Genymobile.scrcpy
```
*(In alternativa, è possibile scaricare l'archivio `.zip` ufficiale dalla pagina GitHub di Genymobile/scrcpy, estrarlo in una cartella e avviare `scrcpy.exe`).*

### 🍎 macOS
Utilizzando **Homebrew** dal Terminale:

```bash
brew install scrcpy
brew install --cask android-platform-tools
```
---

## 🔌 Step 2: Primo Avvio tramite Cavo USB

1. Collega il telefono al PC con un **cavo USB dati** (non solo ricarica).
2. Sul telefono apparirà *"Consenti l'accesso ai dati del telefono"* -> Tocca **Consenti**.
3. Apri il terminale sul PC e lancia:
   ```bash
   scrcpy
   ```
4. Guarda lo schermo del telefono: apparirà il pop-up **"Consentire debug USB?"**. Spunta **"Consenti sempre da questo computer"** e tocca **OK / Consenti**.
5. Se `scrcpy` si è chiuso durante l'attesa dell'autorizzazione, rilancia semplicemente `scrcpy` nel terminale.

---

## 📶 Step 3: Configurazione Senza Fili (Wi-Fi / Hotspot)

Per usare il telefono senza cavi, entrambi i dispositivi devono trovarsi **sulla stessa rete Wi-Fi o sullo stesso Hotspot**.

### Attivazione Iniziale (richiede il cavo per 5 secondi)
1. Collega il telefono via USB al PC.
2. Attiva la porta di ascolto wireless (`5555`) tramite ADB:
   * Su Linux (Snap):
     ```bash
     scrcpy.adb tcpip 5555
     ```
   * Su Windows / macOS:
     ```bash
     adb tcpip 5555
     ```
3. **Scollega subito il cavo USB** dal telefono.
4. Scopri l'indirizzo IP del telefono andando su **Impostazioni > Info sul telefono > Stato > Indirizzo IP** (es. `192.168.1.50` o `10.197.194.105`).
5. Avvia `scrcpy` puntando all'IP del telefono:
   ```bash
   scrcpy --tcpip=INDIRIZZO_IP_DEL_TELEFONO
   ```

*(Nota: la modalità Wi-Fi sul telefono resta attiva anche se stacchi e riattacchi il Wi-Fi. Si disattiva solo quando riavvii completamente lo smartphone, nel qual caso basterà ripetere i punti 1-3).*

---

## 🛠️ Troubleshooting: Problemi Comuni e Soluzioni Reali

### 1. La finestra si apre con una "X" rossa e si chiude subito (`WARN: Device disconnected` / errore VA-API)
* **Causa:** Incompatibilità tra la decodifica video hardware della scheda grafica (`vaapi` / FFmpeg) e il flusso video, oppure banda Wi-Fi dell'hotspot saturata.
* **Soluzione:** Forza il rendering software e riduci leggermente risoluzione/bitrate su Wi-Fi:
  ```bash
  # Via USB stabile
  scrcpy -d --render-driver=software

  # Via Wi-Fi / Hotspot leggero e fluido
  scrcpy --tcpip=10.197.194.105 -m 800 -b 2M --render-driver=software
  ```

### 2. Errore `ERROR: Device is unauthorized`
* **Causa:** Manca l'autorizzazione RSA sullo schermo del telefono.
* **Soluzione:** Sblocca lo schermo del telefono e accetta il pop-up. Se non compare, scollega il cavo, vai in **Opzioni sviluppatore > Revoca autorizzazioni debug USB**, ricollega il cavo e riprova.

### 3. Errore `error: no devices/emulators found`
* **Causa:** Hai lanciato un comando USB (`adb tcpip 5555` o `scrcpy -d`) senza avere il cavo collegato, oppure il cavo è difettoso/solo ricarica.
* **Soluzione:** Verifica il collegamento fisico o passa al comando diretto con `--tcpip=IP`.

### 4. Il Wi-Fi non si connette nemmeno con l'IP corretto
* **Causa:** Alcuni hotspot mobili o router aziendali hanno attiva la funzione **AP Isolation / Client Isolation**, che impedisce ai dispositivi connessi di comunicare tra loro.
* **Soluzione:** Verifica la raggiungibilità dal terminale con `ping -c 3 INDIRIZZO_IP`. Se ottieni `100% packet loss`, la rete sta bloccando il traffico locale e dovrai usare il cavo USB.

---

## ⚡ Bonus: Scorciatoie Rapide su Linux (Alias)

Per evitare di riscrivere comandi lunghi ogni volta, aggiungi queste scorciatoie al tuo file `~/.bashrc`:

```bash
# 1. Avvio rapido via cavo USB
echo "alias telusb='scrcpy -d --render-driver=software'" >> ~/.bashrc

# 2. Attivazione porta Wi-Fi (da usare col cavo inserito dopo un riavvio del telefono)
echo "alias telattiva='scrcpy.adb tcpip 5555'" >> ~/.bashrc

# 3. Avvio rapido in Wi-Fi (senza cavo - sostituisci con l'IP del tuo telefono)
echo "alias telwifi='scrcpy --tcpip=10.197.194.105 -m 800 -b 2M --render-driver=software'" >> ~/.bashrc

# Ricarica la configurazione
source ~/.bashrc
```

### Scorciatoie da Tastiera Utili (mentre Scrcpy è aperto)
* **`Alt + O`**: Spegne lo schermo fisico del telefono (continui a vederlo sul PC).
* **`Alt + Shift + O`**: Riaccende lo schermo fisico del telefono.
* **`Alt + F`**: Attiva/disattiva schermo intero.
* **`Alt + H`** (o tasto centrale del mouse): Torna alla schermata Home.
* **`Alt + B`** (o tasto destro del mouse): Tasto Indietro.
