<div align="center">

# <img src="https://githubusercontent.com" width="38" height="38" align="center" /> Scrcpy Lab: Controllare Android dal PC

![Android](https://shields.io)
![Linux](https://shields.io)
![Windows](https://shields.io)
![macOS](https://shields.io)

**Guida pratica per installare, configurare e usare Scrcpy su Linux, Windows e macOS via USB e Wi-Fi.**

*(Nota: Scrcpy supporta solo dispositivi **Android**; per iPhone/iOS occorrono soluzioni basate su AirPlay).*

</div>


---

## 🏗️ Schema dell'Architettura (USB vs Wi-Fi)

```mermaid
flowchart LR
    subgraph PHONE["📱 Dispositivo Android"]
        DEV["⚙️ Opzioni Sviluppatore<br/>Debug USB: ON"]
        SRV["⚡ Server Scrcpy in RAM<br/>(Nessuna app installata)"]
        DEV --> SRV
    end

    subgraph CONN["🔗 Canale di Connessione"]
        USB["🔌 Cavo USB Dati<br/>(Latenza minima)"]
        WIFI["📶 Wi-Fi / Hotspot<br/>(Porta TCP 5555)"]
    end

    subgraph PC["💻 Laptop / Desktop (Linux, Win, Mac)"]
        CLI["🖥️ Client Scrcpy + ADB"]
        VID["🎬 Finestra Video H.264"]
        INP["🖱️⌨️ Mouse, Tastiera & File"]
        CLI --> VID
        CLI --> INP
    end

    SRV <==>|"Flusso Video & Comandi"| USB
    SRV <-.->|"Modalità Wireless"| WIFI
    USB <==> CLI
    WIFI <-.-> CLI

    style PHONE fill:#e8f8f0,stroke:#3DDC84,stroke-width:2px,color:#000
    style PC fill:#eef6fc,stroke:#0078D6,stroke-width:2px,color:#000
    style CONN fill:#fff8e6,stroke:#f5a623,stroke-width:2px,color:#000
```
---

## ✨ Vantaggi di Scrcpy

* **Reattività:** Latenza bassissima (35-70 ms) per scrivere e navigare senza ritardi.
* **Nessuna app sul telefono:** Viene eseguito temporaneamente in RAM senza root.
* **Controllo completo:** Usa mouse e tastiera fisica del PC sul display Android.
* **Condivisione rapida:** Copia/incolla bidirezionale e trascinamento file nella finestra.
* **Risparmio batteria:** Puoi spegnere lo schermo del telefono mentre lo usi dal PC.

---

## 📋 Prerequisiti sul Telefono Android

1. Apri **Impostazioni** > **Informazioni sul telefono**.
2. Tocca **7 volte** su **Numero build** per attivare la modalità sviluppatore.
3. Vai in **Opzioni sviluppatore** e attiva **Debug USB**.
4. *(Solo su Xiaomi/Redmi/POCO)*: Attiva anche **Debug USB (Impostazioni di sicurezza)**.

---

## 💻 Step 1: Installazione sui Sistemi Operativi

### 🐧 Linux (Ubuntu / Debian)
```bash
sudo apt update
sudo snap install scrcpy
sudo snap connect scrcpy:raw-usb
sudo snap connect scrcpy:joystick
```

### 🪟 Windows (10 / 11)
```powershell
winget install Genymobile.scrcpy
```

### 🍎 macOS
```bash
brew install scrcpy
brew install --cask android-platform-tools
```
---

## 🔌 Step 2: Avvio via Cavo USB

1. Collega il telefono al PC con un cavo dati e tocca **Consenti** sullo schermo.
2. Lancia `scrcpy` nel terminale e accetta la richiesta **Debug USB** sul telefono.

---

## 📶 Step 3: Modalità Senza Fili (Wi-Fi)

Con entrambi i dispositivi sulla stessa rete:

1. Collega il cavo USB per 5 secondi e apri la porta di rete:
   * **Linux (Snap):** `scrcpy.adb tcpip 5555`
   * **Windows / macOS:** `adb tcpip 5555`
2. Scollega il cavo e controlla l'IP del telefono in **Impostazioni > Info telefono > Stato**.
3. Avvia senza fili: `scrcpy --tcpip=IP_TELEFONO`

---

## 🛠️ Soluzione Problemi Comuni

* **Schermata con X rossa / Errore VA-API:** Usa il rendering software:
  `scrcpy -d --render-driver=software` (USB) oppure `scrcpy --tcpip=IP -m 800 -b 2M --render-driver=software` (Wi-Fi).
* **Device unauthorized:** Revoca le autorizzazioni debug nelle Opzioni sviluppatore, ricollega il cavo e accetta il pop-up.
* **Wi-Fi bloccato su Hotspot:** Verifica con `ping -c 3 IP_TELEFONO` che l'hotspot non abbia l'isolamento client attivo.

---

## ⚡ Scorciatoie Rapide

### Alias per Linux (`~/.bashrc`)
* `alias telusb='scrcpy -d --render-driver=software'`
* `alias telattiva='scrcpy.adb tcpip 5555'`
* `alias telwifi='scrcpy --tcpip=IP_TELEFONO -m 800 -b 2M --render-driver=software'`

### Tasti Rapidi nella Finestra
* **`Alt + O`**: Spegne lo schermo fisico del telefono (`Alt + Shift + O` per riaccenderlo).
* **`Alt + F`**: Schermo intero | **`Alt + H`**: Home | **`Alt + B`**: Indietro.
