# 🏋️‍♂️ VECTA App – Analisi VBT di squat e stacco

**VECTA App** (nata come *PowerLift AI*) è la web app del progetto [**VECTA**](https://github.com/flaviovisconti/vecta). Analizza squat e stacco da video o dalla webcam con un modello di visione artificiale e misura la velocità del bilanciere ripetizione per ripetizione (Velocity Based Training). Può leggere i dati del sensore VECTA via Bluetooth per una misura più precisa.

<p align="center">
  <img src="docs/screenshot_video.png" width="30%" alt="Analisi video: scelta dell'esercizio e caricamento del video">
  <img src="docs/screenshot_live.png" width="30%" alt="Live tracking con fotocamera e sensore Bluetooth">
  <img src="docs/screenshot_dati.png" width="30%" alt="Storico delle sessioni">
</p>
<p align="center"><sub>Analisi video · Live con fotocamera e sensore · Storico (con dati di esempio)</sub></p>

> **Nota sullo sviluppo:** progetto realizzato con il supporto di strumenti di AI generativa (es. Claude) per la scrittura del codice. Idea, requisiti, scelte tecniche, integrazione con il sensore e test sono stati curati da me.

## 🚀 Funzionalità

* **Analisi da video o live:** carica un video dalla galleria oppure usa la webcam, scegliendo tra squat e stacco.
* **Rilevamento della posa:** MediaPipe Pose individua anca, ginocchio e caviglia e disegna la linea della gamba sul video.
* **Profondità dello squat:** calcolo dell'angolo del ginocchio per verificare se la ripetizione arriva sotto il parallelo.
* **Conteggio ripetizioni e velocità:** velocità di picco per ogni ripetizione in m/s, stimata dalla camera.
* **Fatica:** perdita di velocità di ogni ripetizione rispetto alla migliore della serie.
* **Sensore Bluetooth:** collegamento via Web Bluetooth al sensore `VBT-Barbell` (VECTA) e calcolo della velocità dai dati dell'accelerometro.
* **Storico:** sessioni salvate nel browser con ripetizioni e velocità migliore.

## 🛠 Tecnologie

* **Framework:** Next.js (App Router), React, TypeScript
* **Visione artificiale:** MediaPipe Pose
* **Interfaccia:** Tailwind CSS, installabile come PWA
* **Hardware:** Web Bluetooth (BLE)

## 📦 Avvio in locale

1. Clona il repository: `git clone https://github.com/flaviovisconti/vecta-app.git`
2. Installa le dipendenze: `npm install`
3. Avvia lo sviluppo: `npm run dev`
4. Apri `http://localhost:3000` in Chrome (necessario per il Bluetooth)

---
*Sviluppato da Flavio Visconti.*
