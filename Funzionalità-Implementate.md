# Funzionalità Implementate

Il gioco "L'Alchimista del Dungeon" offre un'esperienza RPG completa con meccaniche di esplorazione, combattimento e crafting.

## 🗺️ Esplorazione del Dungeon

- **3 livelli tematici**: Foresta, Caverne, Palude
- **9 stanze totali**: organizzate in ingressi, sale mostri e tane dei boss
- **Movimento**: DPad con 4 direzioni (nord/sud/est/ovest)
- **Porte normali**: permettono il passaggio tra stanze adiacenti
- **Porte nascoste**: sbloccate solo dopo aver sconfitto il boss della stanza
- **Sistema di teletrasporto**: passaggio tra livelli dopo aver sconfitto il boss

## ⚔️ Sistema di Combattimento

- **Combattimento a turni** con attacco base e uso di pozioni
- **Sistema di debolezze e resistenze elementali** (Fuoco, Acqua, Terra, Luce, Veleno)
- **Analisi nemici**: pozione "Occulus Veritatis" rivela debolezze e resistenze
- **Fuga**: 50% di probabilità di fuga dai mostri comuni
- **Boss**: impossibilità di fuga, obbligatorio sconfiggerli
- **Effetti a turni**: veleno, buff e debuff con durata

## 🔮 Sistema Alchemico SHEN

- **Cerchio alchemico**: interfaccia dedicata per la trasmutazione
- **Meccanica a valori**: somma dei valori degli ingredienti determina la pozione creata
- **16 ricette scopribili** distribuite su 3 livelli
- **1 ricetta segreta**: Elisir dell'Immortalità (valore 628, 4 ingredienti specifici)
- **Libro Alchemico**: interfaccia a pagine per consultare le ricette scoperte
- **Slot SHEN**: aumentano con il livello (da 4 a 12)

## 📈 Sistema di Progressione

- **XP e level up**: formula `50 * livello²` per il prossimo livello
- **Livello massimo**: 50
- **Scelta bonus** ad ogni level up:
  - HP massimo
  - Attacco
  - Difesa
  - AP massimo
  - Capacità inventario
- **Bonus milestone**: ogni 5 livelli viene sbloccata una pozione speciale
- **Bonus scalati**: i valori dei bonus crescono con il livello

## 💾 Sistema di Salvataggio

- **Salvataggio in JSON** nella cartella `saves/`
- **Nomi personalizzati** per i salvataggi
- **Caricamento da lista** dei salvataggi disponibili
- **Controllo sovrascrittura** con conferma

## 🔄 Sistema di Respawn

- **Mostri e item**: respawn ogni 30 secondi nelle stanze non-boss
- **Sale Mostri** (stanze 2, 5, 8): 6 mostri e 6 item invece di 2
- **Boss con tempi differenziati**:
  - Guardiano della Foresta (Stanza 3): 30 minuti
  - Golem di Pietra (Stanza 6): 60 minuti
  - Basilisco della Palude (Stanza 9): 120 minuti
- **Countdown visibile** per il respawn dei boss

## 🎨 Interfaccia Grafica

- **Griglia 15x15** con rendering JavaFX
- **Temi visivi** diversi per ogni livello (colori di muri, pavimento, ostacoli)
- **Overlay modali** per inventario, libro alchemico, SHEN, level up
- **Barra statistiche** in alto (HP, AP, LIV, XP, Stanza, ATT, DEF)
- **Area dialoghi** per i messaggi di gioco
- **Controlli DPad + pulsante A** per l'interazione