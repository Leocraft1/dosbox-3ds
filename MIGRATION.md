
---

## Aggiornamento — Fase 2, primo pacchetto (backend dynrec ARM a 32 bit)

Consegna successiva alla Fase 0. Riassunto, dettagli nei file stessi e in
`GLUE_CHECKLIST.md`.

### Decisioni prese in questa fase

- Backend di generazione codice preso **verbatim da DOSBox-X** (mantenuto,
  non dal fork abbandonato), confermato byte-identico a `risc_armv4le.h`
  del fork per la parte core.
- Cache coerenza: **non** la via inizialmente proposta (SVC standard
  `svcFlushProcessDataCache` da sole) — verificato che quelle coprono solo
  la cache dati. Serve in aggiunta `svcInvalidateEntireInstructionCache`
  (SVC 0x94), custom di Luma3DS, non del kernel stock. Implementato in
  `platform/ctr/src/ctr_cache.c`.
- Permesso di memoria RWX per il JIT: resta `ctr_memory.c` (Fase 0),
  nessun cambiamento — ma vedi il punto da testare empiricamente più sotto.
- Hook di integrazione nel decoder spostati da `cache_block_closing()`
  (vestigiale in dosbox-staging) a `dyn_mem_set_access()`/
  `dyn_cache_invalidate()` in `dyn_cache.h` — vedi `patches/`.

### File consegnati in questo pacchetto

- `platform/ctr/core_dynrec/risc_armv4le*.h` (6 file, da DOSBox-X, con
  `risc_armv4le-common.h` adattato: hook 3DS spostato, `cache_block_before_
  close()` aggiunto — mancava, causava errore di link).
- `platform/ctr/src/ctr_cache.c`/`.h` (nuovo, sostituisce `ctr_cache.s`).
- `platform/ctr/src/ctr_memory.c`/`.h` (invariati da Fase 0, copiati qui
  per comodità).
- `patches/core_dynrec.cpp.patch`, `patches/dyn_cache.h.patch` — patch
  reali, testate con `patch -p1` contro un clone pulito e corrente di
  dosbox-staging.
- `GLUE_CHECKLIST.md` — stato verificato vs. congetturato, trappole del
  preprocessore, cosa resta da compilare per davvero.

### Non consegnato in questo pacchetto, deliberatamente

L'adattamento riga-per-riga di `decoder.h`/`operators.h` stessi non è
stato riscritto: il controllo incrociato dei simboli (vedi
`GLUE_CHECKLIST.md`) dà un segnale positivo forte, ma solo una compilazione
reale con devkitARM può confermare la compatibilità di tipo/firma. Non
c'è devkitARM in questo ambiente — il prossimo passo concreto è montare
una build (anche solo di prova, `-fsyntax-only`) con la toolchain di Fase 0
contro questi file.

---

## Aggiornamento — Fase 2b (verifica del branch caricato, repo_1.zip)

Controllo richiesto dall'utente sul branch `staging-port` con i file di
Fase 0/2 già integrati e dosbox-staging importato. Esito: **due file sono
nel posto sbagliato**, più un problema reale in CMakeLists.txt non ancora
coperto dalle patch precedenti.

### 1. Collocazione sbagliata (da correggere prima di qualunque build)

Trovato nel branch caricato:
- `ctr_memory.c`/`.h` in `platform/ctr/src/` (root del repo) — questa è
  la struttura di comodo usata per CONSEGNARE il pacchetto zip, non la
  destinazione reale. Va in `src/platform/ctr/`.
- `ctr_cache.c`/`.h` in `src/cpu/platform/ctr/` — posizione diversa
  ancora, e diversa da `ctr_memory.c`. Va anche questo in
  `src/platform/ctr/`, accanto a `ctr_memory.c`.

Conseguenza concreta: gli `#include` relativi già scritti in
`risc_armv4le-common.h` (`../../platform/ctr/ctr_memory.h`, `.../ctr_cache.h`)
e nella patch di `dyn_cache.h` (`../platform/ctr/ctr_memory.h`,
`.../ctr_cache.h`) assumono entrambi `src/platform/ctr/` — con la
collocazione attuale, nessuno dei quattro include si risolve. Non è un
dettaglio stilistico, la build si fermerebbe su "file non trovato" al
primo tentativo.

**Correzione**: spostare entrambe le coppie di file in `src/platform/ctr/`
(creare la cartella se non esiste), lasciando invariati gli `#include`
nelle patch già consegnate — sono scritti assumendo proprio questa
posizione.

### 2. CMake: il fallimento segnalato è esattamente quello atteso, più un bug trovato leggendo oltre

Confermato: `CMakeLists.txt` nel branch caricato non ha ancora nessuna
delle modifiche di Fase 2b (il blocco di rilevamento CPU si ferma ancora a
x86_64/arm64, `FATAL_ERROR "Unknown processor"` per qualunque altro
valore di `CMAKE_SYSTEM_PROCESSOR`, incluso "arm" impostato dal nostro
toolchain file). Il fallimento segnalato è quindi normale, non un sintomo
di qualcos'altro rotto — mancava semplicemente questo pezzo, mai
consegnato prima d'ora.

Consegnate ora due nuove patch:
- `patches/CMakeLists.txt.patch` — aggiunge il ramo `elseif
  (CMAKE_SYSTEM_PROCESSOR STREQUAL "arm")` con `C_TARGET_CPU_ARM32 ON` e
  le macro companion (`C_DYNREC ON`, `C_DYNAMIC_X86 OFF`, `C_FPU_X86 OFF`,
  `C_UNALIGNED_MEMORY OFF`, `C_PER_PAGE_W_OR_X OFF`).
- `patches/dosbox_config.h.in.cmake.patch` — aggiunge
  `#cmakedefine01 C_TARGET_CPU_ARM32` e le due define legacy
  (`ARMV7LE`/`C_TARGETCPU`) richieste da `risc_armv4le.h` per scegliere
  correttamente la variante `-o3.h` (vedi la trappola del preprocessore
  già descritta in `GLUE_CHECKLIST.md`).

**Bug trovato leggendo oltre il blocco previsto**: più sotto in
`CMakeLists.txt` c'è un `set(C_PER_PAGE_W_OR_X ON)` incondizionato (riga
~335 nella versione clonata per questa verifica) che avrebbe
silenziosamente sovrascritto l'OFF impostato nel nuovo ramo ARM32,
vanificando la scelta di tenere la cache del JIT permanentemente RWX.
Corretto anche quello, avvolgendolo in `if (NOT C_TARGET_CPU_ARM32)`.

Le quattro patch (le due di Fase 2 più queste due nuove) sono state
verificate applicarsi **tutte e quattro in sequenza, senza conflitti**, su
un clone pulito e corrente di dosbox-staging.

### Stato dopo questa consegna

- `GLUE_CHECKLIST.md` punto 1 ("config header mancante") risolto.
- Rimane aperto: spostare i file (sezione 1 sopra — non automatizzato qui,
  da fare sul tuo branch), poi una vera build con devkitARM (unico modo
  per scoprire errori di tipo/firma che un controllo per-nome non vede),
  poi il test empirico Luma3DS v9.0+ sui permessi SVC.

---

## Aggiornamento — Fase 2c (dietrofront sul CMakeLists.txt ufficiale)

Il fallimento su GitHub Actions ("Unknown system Generic") ha confermato,
con prove concrete, che far passare la build 3DS dal `CMakeLists.txt`
ufficiale di dosbox-staging era la strada sbagliata — esattamente quello
che la Fase 0 aveva già deciso di evitare, deviazione poi persa di vista
durante la Fase 2b. Letto oltre il punto di errore: quel file richiede,
tutti `REQUIRED` senza alternativa per il 3DS, vcpkg attivo più
`find_package` su SDL3, SDL3_image, iir, PNG, OpenGL, FluidSynth, MT32Emu.
Continuare avrebbe significato una ventina di cicli di patch-and-retry su
GitHub Actions, uno per ogni dipendenza mancante.

### Decisione

Le due patch di Fase 2b sul `CMakeLists.txt` ufficiale sono **ritirate**
(spostate in `patches/deprecated/`, non cancellate, per riferimento). Al
loro posto: `platform/ctr/CMakeLists.txt`, un progetto CMake **a sé
stante** che non include né invoca in alcun modo il `CMakeLists.txt` di
dosbox-staging.

### Perché uno smoke test prima dell'emulatore vero

Prima di rischiare di scoprire contemporaneamente due categorie di
problemi — "la toolchain/CI funziona?" e "il codice di dosbox-staging
compila per questo target?" — meglio isolarle. `platform/ctr/hello/main.c`
è un programma libctru banale, zero dipendenze da dosbox-staging: se
fallisce, il problema è nella toolchain o nella CI, non nel codice che
stiamo migrando. Se passa e il `.3dsx` risultante si avvia davvero sul tuo
New3DS XL, abbiamo la conferma che l'intera catena (devkitARM → CMake →
CI → packaging `.3dsx`) funziona, prima di aggiungere qualunque sorgente
reale dell'emulatore.

### Consegnato in questo pacchetto

- `platform/ctr/CMakeLists.txt` + `platform/ctr/hello/main.c` (nuovo,
  destinazione: root del repo, non `src/`).
- `.github/workflows/build-3ds.yml` aggiornato per costruire questo
  smoke test invece del target (non ancora esistente) dell'emulatore.
- Tutto il resto di Fase 2/2b invariato e riconfermato valido: le due
  patch su `core_dynrec.cpp`/`dyn_cache.h`, `ctr_memory.c`/`.h`,
  `ctr_cache.c`/`.h`, i backend `risc_armv4le*.h`, i due `.rsf`.

### Prossimo passo, nell'ordine

1. Far girare questo smoke test su GitHub Actions — deve produrre
   `hello.3dsx` come artifact scaricabile.
2. Provarlo davvero sul New3DS XL (Homebrew Launcher) — deve mostrare il
   testo e rispondere a START.
3. Solo dopo 1 e 2 confermati: iniziare ad aggiungere, un file alla volta
   e non a blocchi, il sottoinsieme reale di sorgenti di dosbox-staging a
   `platform/ctr/CMakeLists.txt` come secondo target — scegliendo quali
   file in base a errori di compilazione reali, non per congettura.

---

## Aggiornamento — smoke test confermato su hardware reale

`hello.3dsx` compilato via CI e testato sul New3DS XL dell'utente: parte,
mostra il testo sullo schermo superiore, risponde a START (uscita pulita).

**Significato**: l'intera catena devkitARM → CMake → CI → packaging
`.3dsx` → Homebrew Launcher → hardware funziona, confermata non solo in
teoria ma su un New3DS XL vero. Da qui in avanti, qualunque problema sarà
nel codice sorgente che aggiungiamo, non nella toolchain — la distinzione
che questo smoke test doveva stabilire prima di rischiare di confonderle.

Prossimo passo: aggiungere un secondo target a `platform/ctr/CMakeLists.txt`
che compili un primo sottoinsieme reale di sorgenti di dosbox-staging,
scelto e ampliato in base a errori di compilazione reali — non deciso in
blocco a priori, per non ripetere l'errore già fatto con il CMakeLists.txt
ufficiale.

---

## Aggiornamento — Fase 3 (primo lotto reale di sorgenti dosbox-staging)

Nota di trasparenza: non ho modo di eseguire la tua CI da qui (nessun
accesso al tuo GitHub Actions, nessun devkitARM in questo ambiente), quindi
"verifica via CI" l'hai da fare tu lanciando il prossimo push — io ho
preparato il lotto con la massima diligenza possibile per lettura diretta
dei file, non per categoria/cartella.

### Metodo

Non ho preso "tutta `src/utils/`" alla cieca. Ho letto la catena di
`#include` di ogni singolo `.cpp` candidato, perché anche dentro `utils/`
alcuni file nascondono dipendenze pesanti: `rwqueue.cpp`, per esempio,
include `capture/image/image_saver.h`, `audio/audio_frame.h`,
`midi/midi.h`, `gui/render/render.h` — quasi certamente istanziazioni
esplicite di template per tipi concreti usati altrove, non bisogni reali
della classe in sé, ma comunque dipendenze che trascinerebbero dentro
SDL3/FluidSynth. **Escluso da questo lotto.**

### File aggiunti

```
src/utils/string_utils.cpp
src/utils/rgb888.cpp
src/utils/unicode_encodings.cpp
src/utils/env_utils.cpp
src/libs/loguru/loguru.cpp   <- necessario: unicode_encodings.cpp chiama LOG_WARNING
```

Chiusura delle dipendenze verificata a mano, file per file: solo libreria
standard C++ più `misc/{compiler,messages,types,logging,support,
std_filesystem}.h`, `dosbox.h`, `dosbox_config.h` (ora generato per
davvero, vedi sotto), `libs/loguru/loguru.hpp`. Nessuna traccia di SDL3,
FluidSynth, mt32emu, PNG in tutta questa catena.

### Il pezzo che mancava: `dosbox_config.h` generato per davvero

Girando la catena di include ho scoperto che `misc/compiler.h` include
`dosbox_config.h` — lo stesso file che dosbox-staging genera da
`src/dosbox_config.h.in.cmake` via `configure_file()`. Visto che non
passiamo più dal `CMakeLists.txt` ufficiale, quella generazione non
avveniva da nessuna parte: l'ho aggiunta direttamente in
`platform/ctr/CMakeLists.txt`, con un `configure_file()` nostro. Per i
flag che sono vere decisioni architetturali (`C_TARGET_CPU_ARM32`,
`C_DYNREC`, `C_PER_PAGE_W_OR_X=0`, ecc.) ho messo i valori già decisi
nelle fasi precedenti. Per i flag che sono genuinamente feature-detection
(`HAVE_STRNLEN`, `HAVE_CLOCK_GETTIME`, ecc.) ho rifatto con
`check_include_file`/`check_symbol_exists` **gli stessi controlli reali**
che fa il `CMakeLists.txt` ufficiale — eseguiti per davvero contro
devkitARM alla tua prossima build, non indovinati da me.

### Rischi noti, lasciati aperti di proposito

Non ho provato a risolverli per congettura — meglio una risposta vera dal
compilatore reale alla prossima CI che un'altra mia ipotesi sbagliata
(vedi i precedenti con i numeri di SVC):
- `misc/support.h` e `loguru.cpp` usano entrambi `<thread>`/`<pthread.h>`
  — se il supporto pthread di devkitARM per 3DS sia completo non è
  verificabile da qui.
- `loguru.cpp` include `<regex>` — il supporto `<regex>` di libstdc++ su
  toolchain embedded è stato storicamente incompleto in alcuni casi.
- Il percorso `LOGURU_SYSLOG`/`<syslog.h>` di `loguru.cpp` è disattivato
  di default (non lo definiamo) — dovrebbe essere innocuo, segnalato qui
  solo perché non resti un mistero se emergesse comunque.

### Prossimo passo

Push, lanciare la CI, mandarmi l'output. Se compila, il prossimo lotto
andrà scelto allo stesso modo — un file alla volta, dipendenze lette a
mano, non per cartella. Se fallisce, l'errore reale ci dirà esattamente
quale delle incognite sopra era il problema, invece di continuare a
indovinare.
