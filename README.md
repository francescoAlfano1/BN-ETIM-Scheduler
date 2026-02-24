
# BN__ETIM – Schedulazione Elaborazione ETIM su Business Cube

Script di automazione per l'avvio schedulato di elaborazioni ETIM nel gestionale ERP **Business Cube**.

## 🛠️ Tecnologie
- VB.NET / ERP Business Cube (`Buscube.exe`)
- File `.bat` + `.bub` (parametri batch)
- Windows Task Scheduler

## 📋 Descrizione
Coppia di file per l'avvio automatizzato in modalità batch di un'elaborazione ETIM all'interno di Business Cube (AEFFE Business). Il file `.bat` lancia l'eseguibile del gestionale passando il file di parametri `.bub`, che definisce la data di elaborazione, la ditta target e le opzioni di esecuzione.

## ✅ Funzionalità principali
- Avvio headless (flag `/B`) del gestionale Business Cube
- Parametrizzazione tramite file `.bub`: data elaborazione, codice ditta, modalità
- Gestione alert tramite codice lista (`liAlert`)

## 💡 Punti di forza
- Automazione di elaborazioni periodiche senza intervento manuale
- Configurazione esternalizzata e facilmente modificabile
- Conoscenza approfondita delle modalità batch di Business Cube

## 🏢 Contesto d'uso
Ambito ERP / gestionale Business Cube — elaborazioni automatizzate ETIM per aziende clienti.

> **Nota:** Business Cube (AEFFE Business) è un gestionale ERP diffuso in ambito manifatturiero e commerciale italiano.
