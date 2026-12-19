# 🔊 Laboratorio Codifica Digitale dei Suoni

Una web app didattica e interattiva per esplorare il passaggio dal **suono analogico (continuo)** al **suono digitale (discreto)** attraverso il **campionamento** e la **quantizzazione**.

Pensata come naturale proseguimento dei laboratori sulla codifica digitale delle immagini (*La Macchina Fotografica Umana* e *Codifica Colori RGB*), questa applicazione risolve il classico problema della visualizzazione delle alte frequenze audio utilizzando una **"Vista Microscopio"** (onda al rallentatore).

🔗 **Accedi al Laboratorio:** [https://andreamineo.github.io/NOME-REPOSITORY/](https://andreamineo.github.io/NOME-REPOSITORY/)

---

## 🎯 Obiettivi Didattici

* Comprendere cosa significa **campionare** un segnale continuo nel tempo (numero di campioni / frequenza in Hz).
* Comprendere cosa significa **quantizzare** l'ampiezza di un segnale in livelli discreti (profondità in bit / *bit depth*).
* Sperimentare in prima persona il legame tra **qualità del suono** e **peso in memoria** (bit, Byte, KB, MB).
* Sperimentare la codifica e la decodifica in un'attività di **sfida a coppie** (*peer-to-peer*).

---

## 🧩 Struttura della Web App

L'applicazione è divisa in **3 schede progressive**:

### 1. Il Microfono (Codifica)
* Gli studenti selezionano una forma d'onda tra quelle disponibili e impostano il **numero di campioni** (8 o 16) e i **bit di quantizzazione** (1, 2 o 3 bit).
* Cliccando sulle colonne verticali del grafico, il "Sensore di Pressione" misura il valore analogico e mostra il livello quantizzato corrispondente.
* Permette di **ascoltare in tempo reale** la differenza tra l'onda analogica originale e la versione digitalizzata a gradini (*Zero-Order Hold*).

### 2. L'Altoparlante (Decodifica)
* Attività speculare per il lavoro a coppie: lo studente inserisce la sequenza di numeri trascritta dal compagno (da tastiera con avanzamento automatico o cliccando direttamente sul grafico).
* L'app ricostruisce l'onda digitale, consente di **ascoltarla** e di **confrontarla percentualmente** con l'onda originale.

### 3. Laboratorio Hi-Fi (Esplorazione Reale)
* Rimossa la modalità "al rallentatore", gli studenti sperimentano con **frequenze di campionamento reali** e **bit depth** su un segnale audio o registrando direttamente dal **microfono del dispositivo**.
* Un calcolatore in tempo reale mostra l'impatto immediato dei parametri sul **peso del file** in Byte, KB e MB.

---

## 🛠️ Tecnologie Utilizzate

* **HTML5 & Canvas API** per la visualizzazione interattiva ad alta nitidezza delle forme d'onda e delle griglie.
* **Web Audio API** per la sintesi sonora in tempo reale, l'effetto *bitcrushing/downsampling* e la registrazione da microfono.
* **Tailwind CSS** per un'interfaccia responsiva e pulita, utilizzabile su PC e tablet.
* **Zero dipendenze / Single File:** l'intera app è contenuta in un unico file `index.html`, pronto per essere ospitato su **GitHub Pages** o eseguito localmente senza installazioni.

---

## 🚀 Come pubblicare su GitHub Pages

1. Carica il file `index.html` nella root del tuo repository.
2. Vai su **Settings** → **Pages**.
3. Sotto **Build and deployment** → **Branch**, seleziona `main` (o `master`) e `/ (root)`, poi clicca **Save**.
4. Dopo qualche istante l'app sarà raggiungibile all'indirizzo `https://andreamineo.github.io/NOME-REPOSITORY/`.

---

## 📄 Licenza

Progetto realizzato a scopo didattico per l'insegnamento dell'Informatica e della Rappresentazione Digitale dell'Informazione. Liberamente utilizzabile e condivisibile a fini educativi.
