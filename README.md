# Database Design Project – Borgo di Grano

## Descrizione

Questo repository contiene la documentazione di un progetto accademico di **Basi di Dati** dedicato alla progettazione di una base di dati per l'azienda agricola **Borgo di Grano**.

Il progetto affronta l'intero processo di progettazione di un database relazionale, partendo dall'analisi dei requisiti fino alla definizione dello schema logico e alla formulazione di query SQL di esempio.

Il repository ha finalità documentale e contiene esclusivamente la relazione del progetto in formato PDF.

---

## Obiettivo del progetto

L'obiettivo del progetto è progettare una base di dati per supportare la gestione operativa di un'azienda agricola familiare del sud Italia.

Il sistema informativo modellato consente di rappresentare e organizzare dati relativi a:

- dipendenti;
- braccianti;
- magazzinieri;
- negozianti;
- terreni agricoli;
- prodotti;
- macchinari;
- depositi;
- transazioni di vendita.

---

## Contenuto del repository

```text
.
├── PROGETTAZIONE DATABASE AZIENDA AGRICOLA BORGO DI GRANO.pdf
├── README.md
└── LICENSE
```

### File principale

- `PROGETTAZIONE DATABASE AZIENDA AGRICOLA BORGO DI GRANO.pdf`  
  Relazione completa del progetto, contenente analisi dei requisiti, progettazione concettuale, progettazione logica, schema E-R, modello relazionale e query.

---

## Fasi del progetto

### 1. Analisi dei requisiti

La prima fase descrive il dominio applicativo e individua le principali informazioni da gestire.  
Sono state definite le entità del sistema, le operazioni previste e un glossario dei termini.

### 2. Progettazione concettuale

La progettazione concettuale include:

- dizionario delle entità;
- dizionario delle relazioni;
- vincoli applicativi;
- vincoli di dominio;
- schema Entity-Relationship.

### 3. Progettazione logica

La progettazione logica comprende la ristrutturazione dello schema E-R, l'eliminazione delle generalizzazioni, la scelta degli identificatori e la trasformazione del modello concettuale in schema relazionale.

### 4. Query

La relazione include esempi di query per interrogare il database, tra cui:

- calcolo della media degli stipendi dei braccianti;
- conteggio dei braccianti associati a un terreno;
- recupero delle vendite relative a un prodotto;
- conteggio delle transazioni per negoziante;
- calcolo del costo totale di un macchinario;
- individuazione dei magazzinieri associati a più depositi.

---

## Modello dati

Il modello logico definito nel progetto include le seguenti relazioni principali:

```text
BRACCIANTE
MAGAZZINIERE
NEGOZIANTE
TERRENO
PRODOTTO
DEPOSITO
TRANSAZIONE
MACCHINARIO
VENDUTO
```

Il progetto include inoltre regole di integrità relative alla disponibilità dei terreni, alla disponibilità dei macchinari, alla vendita dei prodotti e alla coerenza delle quantità presenti nei depositi.

---

## Tecnologie e competenze coinvolte

- Analisi dei requisiti
- Progettazione concettuale di database
- Modellazione Entity-Relationship
- Progettazione logica relazionale
- Normalizzazione e ristrutturazione dello schema
- Vincoli di dominio e integrità
- SQL query design
- Documentazione tecnica

---

## Note

Questo repository non contiene codice sorgente o script eseguibili.  
Non è necessario installare dipendenze o configurare ambienti di sviluppo.

Per consultare il progetto è sufficiente aprire il file PDF presente nel repository.

---

## Licenza

Questo progetto è distribuito sotto licenza MIT per quanto riguarda la documentazione prodotta dall'autore.  
Consulta il file `LICENSE` per maggiori dettagli.

---

## Autore

**Enrico Barbatano**
