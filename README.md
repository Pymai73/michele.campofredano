# Michele Campofredano — Portfolio Personale

Sito web statico monopagina (SPA) dedicato al portfolio e alla biografia personale, progettato con un layout editoriale minimale ispirato allo stile di *Matej Latin* e supporto nativo per la modalità scura.

## 🛠️ Stack Tecnologico

* **HTML5 Semantico**: Struttura accessibile con scorrimento fluido (`scroll-smooth`) e gestione delle ancore di sezione.
* **Tailwind CSS (via CDN)**: Framework utility-first configurato con palette cromatica e font custom direttamente nel `<head>`, senza necessità di bundler o processi di compilazione.
* **Google Fonts**: Abbinamento tipografico tra **Inter** (sans-serif geometrico per titoli e menu di navigazione) e **Lora** (serif editoriale per i contenuti testuali).
* **Vanilla JavaScript**: Logica client-side leggera per la persistenza del tema (Dark/Light Mode) e l'interattività dell'interfaccia.

## 📐 Architettura e Funzionalità

* **Layout a Due Colonne**:
  * **Sidebar Fissa (`sticky`)**: Contiene avatar (integrato in Base64 per caricamento immediato), presentazione sintetica, menu di navigazione in minuscolo *bold* e toggle per il cambio tema.
  * **Area Contenuti Editoriale**: Sezioni verticali navigabili tramite segnalibri (`#about`, `#esperienza`, `#progetti`, `#calisthenics`, `#ballo`, `#team-building`, `#impegni-sociali`) con supporto per contenuti multimediali embedded (YouTube Shorts).
* **Design System Editoriale**: Palette personalizzata inspirata alla carta stampata (`paper`, `offwhite`, `ink`, `muted`) con varianti dedicate per il tema scuro (`darkpaper`, `darkoffwhite`, `darkink`).
* **Prevenzione FOUC (Flash of Unstyled Content)**: Uno script inline nell'intestazione legge `localStorage` prima del rendering del `<body>`, applicando immediatamente la classe `.dark` ed evitando sfarfallii visivi al caricamento.
* **Banner Informativo Richiudibile**: Avviso superiore discreto con istruzioni rapide di navigazione, rimovibile dal DOM con un clic.

## 🚀 Utilizzo e Personalizzazione

Il progetto è completamente self-contained e non richiede dipendenze server.
*(Opzionale)* Per sostituire l'avatar nella sidebar, modifica l'attributo `src` del tag `<img>` all'interno di `<aside>` con il percorso di un file `.webp` o `.jpg` locale.

---

## 🌐 Portfolio Personale e Mission

Visita il sito online: **[michelecampofredano.it](https://michelecampofredano.github.io/michele.campofredano/)**
