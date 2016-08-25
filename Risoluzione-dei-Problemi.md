Se non riesci ad avviare il tuo 3DS, si prega di consultare la sezione relativa al tuo problema e seguire le istruzioni. Una volta che le soluzioni risolvono il problema, potrai procedere nella guida principale.


(Questa sezione è abbastanza lunga, prova a usare Ctrl+F per cercare il tuo problema.)

**Se non riesci a risolvere il problema ed hai bisogno d'aiuto, si prega di incollare il contenuto di tutti i file .log rilevanti nella vostra root dell'SD su [GitHub Gist](https://gist.github.com), poi per essere aiutato vieni con una dettagliata descrizione e di parlare con noi dicendo anche tutte le soluzioni che hai provato.**

## <a name="ts_browser" />Un exploit (falla) basato sul browser non funziona
Gli exploit basati sul browser (come browserhax e 2xrsa) sono veramente instabili e crashano frequentemente, ma possono essere "risolti" seguendo le prossime istruzioni.

1. Apri il browser, e apri le impostazioni del browser
   1. Vai fino alla fine delle impostazioni e clicca Elimina tutti i dati salvati
   2. Riprova l'exploit

## <a name="ts_safe_a9lh" />Il sistema si avvia direttamente in SafeA9LHInstaller
Hai copiato il file `ar9loaderhax.bin` sbagliato nella tua scheda SD (si deve solo copiare la cartella `3ds` e il file `SaveA9LHInstaller.dat` dall'archivio SaveA9LHInstaller che hai scaricato.

1. Usa il corretto`arm9loaderhax.bin`
   1. Copia `arm9loaderhax.bin` dallo zip di Luma3DS nella root della tua SD
   2. Riavvia tenendo premuto SELECT e continua

## <a name="ts_safe_a9lh_screen" />SaveA9LHInstaller mostra una schermata glitchata (errata)
Questo accade raramente, la ragione è sconosciuta. I pulsanti funzionano lo stesso, ma lo schermo sarà glitchato.

1. Segui le istruzioni normalmente
   1. Premi SELECT e arm9loaderhax verrà installato
   2. La console si riavvierà

## <a name="ts_dsiware" />Dopo aver fatto il downgrade DsiWare 

1. Se non hai il gioco comprato, completa il tuo NNID dove hai comprato il gioco nel **3DS #2** e scaricalo sul **3DS #2**
1. Sul **3DS #1**, fai [il DsiWare Downgrade - sezione III - installazione del salvataggio](DSiWare-Downgrade#section-iii---installing-the-save)
3. Sul **3DS #1**, vai nelle impostazioni della console, "Gestione Dati", "DSiWare", poi copia il gioco DSiWare sulla tua SD
4. O metti l'SD del **3DS #1** nel **3DS #2**, o rinominare la cartella `Nintendo 3DS` del **3DS #2** e copiare la cartella  `Nintendo 3DS` dalla SD del **3DS #1** alla SD del **3DS #2**
4. Sul **3DS #2**, vai nelle impostazioni della console, "Gestione Dati", "DSiWare", e poi copia il gioco DsiWare nella console
5. Return your SD cards to normal, then continue with the DSiWare Downgrade

## <a name="ts_otp_helper" />Decrypt9 o HourGlass9 non ripristinano / trovano i backup della NAND

1. Assicurati di non avere nessuna cartella chiamata "Decrypt9" sulla **root** della tua SD
1. Prova a riscaricare e copiare i file di OTPHelper
3. Prova a controllare la tua SD con qualcosa simile a `fsck.vfat <sd partition path>` (on *nix) o `CHKDSK <sd drive letter> /F` (su Windows)
2. Prova a fare il backup dei file della tua SD, formattala e ricopia i file
5. Prova una SD differente

## <a name="ts_sys_down" />Schermo nero durante l'avvio della SysNAND 

1. Prova ad avviare il 3DS senza l'SD, e reinserirla dopo l'avvio.
   1. Spegni il tuo 3DS premendo il pulsante power.
   2. Estrai l'SD.
   3. Accendi il 3DS.
   4. Quando la schermata HOME appare, reinserisci la sheda SD.
2. Se hai l'HardMod e un backup della NAND, flasha il backup della SysNAND.
3. Prova ad avviare il 3DS in modalità recovery ed ad aggiornare il tuo sistema.    
   *Questo probabilmente non funzionerà su un Old 3DS downgraedato alla 2.1*    
   **Questo MANDERÀ IN BRICK IL NEW 3DS*
   1. Spegni il 3DS downgraedato alla 2.1.0 tenendo premuto il pulsante Power.
   2. Tieni premuto L+R+A+SU.
   3. Accendi il 3DS.
   4. Se entri in modalità sicura, aggiorna il 3DS *solo se si ha un entrypoint all'ultima versione del firmware ed è possibile downgraedare il 3DS da là* e riprova il downgrade.
4. Il tuo 3DS potrebbe essere brickato. Per supporto, chiedi aiuto a [#3dshacks su Rizon IRC](https://gate.omicron.pw/).

## <a name="ts_sys_a9lh" />Schermo nero all'avvio della SysNAND dopo l'installazione di arm9loaderhax

1. Assicurati di avere un payload funzionante.
   1. Controlla l'esistenza di `arm9loaderhax.bin` nella root della tua SD.
2. Prova a resettare il config di Luma e aggiustare le impostazioni
   1. Cancella `/luma/config.bin` dalla tua SD
   2. Imposta le tue opzioni quando il 3DS si accende
2. Prova ad avviare Hourglass9
   2. Su Luma3DS, premi START durante l'avvio
3. Prova ad eliminare l'extdata del menù home
   13. Vai a `/Nintendo 3DS/(32 caratteri)/(32 caratteri)/extdata/00000000/` sulla tua SD
       + EUR Region: Cancella `00000098`
       + JPN Region: Cancella `00000082`
       + USA Region: Cancella `0000008f`
5. Se **non** stai usando la NAND 3.x o 4.x, assicurati di non avere il `firmware.bin` nella cartella `/luma/`
4. Se sei sulla NAND 3.X o 4.X, assicurati di aver copiato il file che adesso scaricherai nella cartella `/luma/`
    + New 3DS: [`firmware.bin`](https://mega.nz/#!U91yCaoR!JU1lB8ZqlihyHXcUCwQs95X4-xIzCF8au3RVq8CbKQw) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDdm9wODhtUDRVMjg))
    + Old 3DS: [`firmware.bin`](https://mega.nz/#!5hsSTK6Q!u3o0qQ8BTcnEXj11kHizg3yKXPxH-JXGNBlKi22YrO0) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQU9DOXZFenRqaXc))
2. Prova [questo payload di test](https://mega.nz/#!YxMiGDhB!VZLv2XPSqFFzEhf4kGMXAdQtSpIGvnp2vu2W1j4o7cc/) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDanVaR3FTUTFqNFU/view?usp=sharing)).
   1. Rinomina `/arm9loaderhax.bin`, se esiste, a una cosa a tuo piacere.
   2. Sposta l'`arm9loaderhax.bin` dall'archivio linkato alla root dell'SD.
   3. Inserisci la SD nel tuo 3DS e accendilo.
   4. Premi (A). Il tuo 3DS dovrebbe spengnersi; questo significa che arm9loaderhax funziona e qualcs'altro è rotto; il tuo dispositivo **non è** brickato.
4. Se tu prima hai downgraedato con Gateway, leggi [questo](https://github.com/AuroraWright/Luma3DS/wiki/FAQ-and-Troubleshooting#i-get-a-black-screen-on-boot-with-an-old-3ds-which-has-been-downgraded-from-the-gateway-menu-in-the-past)
3. Il tuo 3DS potrebbe essere brickato. Per assistenza, chiedi aiuto a [#3dshacks su Rizon IRC](https://gate.omicron.pw/).

## <a name="ts_sys_blue" />Schermo blu all'avvio (bootrom error)

1. Il tuo 3DS è brickato.
2. Hsi bisogno della [hardmod](https://gbatemp.net/threads/414498/) o riparare / rimpiazzare il device.
