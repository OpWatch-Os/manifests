# OpWatch-Os manifests

Manifest Android `repo` per organizzare i sorgenti del **OnePlus Watch 3 43 mm, OPWE242**. Il manifest principale acquisisce le due pubblicazioni ufficiali OnePlus relative ad A.123 / Wear OS 5, fissate a commit precisi. I fork conservano codice, storia e licenze upstream.

Questo workspace serve allo sviluppo e all'analisi del kernel. Un prodotto Android completo, i componenti proprietari Wear OS, una ROM compilata e un percorso di installazione non sono ancora disponibili. La versione dei sorgenti pubblicati è **Linux 5.15.167**; il dispositivo A.165 osservato usa **5.15.185**, quindi la corrispondenza con il kernel corrente e la compatibilità dei moduli restano da verificare.

## Acquisire i sorgenti kernel

Usare Linux e un filesystem con distinzione tra maiuscole e minuscole, permessi POSIX e symlink. L'archivio kernel contiene nomi che collidono sui normali filesystem Windows. Su WSL usare una directory Linux, per esempio `~/opwatch-kernel`, dopo aver predisposto WSL; un percorso Windows montato sotto `/mnt/` può non preservare i requisiti.

Installare Git, Python 3 e il launcher `repo` seguendo la [documentazione Android](https://source.android.com/docs/setup/download/downloading). In una directory vuota, separata dal clone di questo repository:

```sh
mkdir -p ~/opwatch-kernel
cd ~/opwatch-kernel
repo init -u https://github.com/OpWatch-Os/manifests -b main -m kernel.xml
repo sync -c -j2
```

Il `default.xml` include lo stesso manifest. Il risultato conserva il layout relativo pubblicato da OnePlus:

```text
src/oneplus-sw5100/                  # repository modules e device tree
  kernel_platform/
    build/
    build.config
    msm-kernel/                     # repository kernel
  vendor/
```

Il progetto kernel si trova dentro il workspace dei moduli in un percorso non occupato da file nel commit dei moduli. Entrambi sono progetti distinti gestiti da `repo`. Non spostare il kernel direttamente sotto `src/`: le configurazioni fanno riferimento a `msm-kernel` rispetto a `kernel_platform`.

## Completare e verificare la build

Le configurazioni pubblicate sono relative a `src/oneplus-sw5100/kernel_platform`. Contengono `MSM_ARCH=monaco`, `BRANCH=android14-5.15` e `CLANG_VERSION=r487747c`. Le due pubblicazioni non bastano per una build ripetibile: nell'archivio esaminato mancano almeno:

- `common/`, richiamato da `GKI_BUILD_CONFIG=common/build.config.gki.aarch64` o dalla variante debug;
- `prebuilts/clang/host/linux-x86/clang-r487747c/`;
- `prebuilts/kernel-build-tools/`, usato dall'ambiente di build;
- `external/dtc/`, compilato dalla configurazione MSM;
- `build/gettop.sh`, richiamato dal `build/build.sh` pubblicato.

`build/kernel/build-tools/path/linux-x86` e il relativo `sysroot` sono invece presenti nel repository dei moduli. Serve ancora verificare tutti gli altri strumenti e input, le configurazioni del prodotto, i moduli OEM e il packaging. Non è stato eseguito un build. I valori di packaging delle configurazioni upstream vanno confrontati con immagini stock e metadati reali del modello prima di produrre immagini per l'hardware.

`sources.lock.json` conserva commit, provenienza e stato degli input. Le dipendenze mancanti hanno revisione `null`: non vengono riempite con rami scelti senza verificarne la compatibilità.

## Riferimento opzionale msm-extra Android 15 QPR2

Il [ramo Google SW5100 Android 15 QPR2](https://android.googlesource.com/kernel/msm-extra/+/refs/heads/android-msm-sw5100-5.15-android15-qpr2) contiene soprattutto moduli audio Qualcomm (`asoc`, `dsp`, `ipc`, `soc`), configurazioni e file di build. È una fonte utile per confronti, distinta dalle modifiche OnePlus e dal kernel completo.

Il repository `OpWatch-Os/android_kernel_google_msm-extra` conserva il ramo selezionato dal repository Google con la sua storia e le sue licenze; è un mirror Git, non un fork GitHub con relazione upstream. Per acquisirlo in **un'altra directory vuota**:

```sh
mkdir -p ~/opwatch-msm-extra-reference
cd ~/opwatch-msm-extra-reference
repo init -u https://github.com/OpWatch-Os/manifests -b main -m upstream-msm-extra.xml
repo sync -c -j2
```

Il manifest fissa il commit `a4327f95421b0070c11fe9c70d0fd05466bf642c` e usa il percorso indipendente `optional/upstream-msm-extra`. Non è incluso dal manifest principale. Il commit integra `LW.UM.2.3.r1-03800-SW5100.0`; la pubblicazione OnePlus A.123 cita `LW.UM.2.3.r1-04300-SW5100.0-1`. Il nome Android 15 del ramo non dimostra che questi moduli siano intercambiabili con quelli di A.123/A.165.

## Base Android e Wear OS

La base Android 17 `android-17.0.0_r1` è registrata come riferimento separato in `sources.lock.json`. Il suo manifest upstream gestisce le numerose dipendenze della piattaforma; queste non sono copiate nel workspace kernel. AOSP e i sorgenti kernel pubblicati non forniscono automaticamente i componenti proprietari Google Wear OS o un prodotto OPWE242 completo.

Il port richiede ancora device tree Android del modello, contratti OEM e HAL, compatibilità ARM32/ARM64, grafica, SELinux, VINTF, AVB e stock corrispondente. Questi manifest non acquisiscono immagini stock, dati personali, credenziali, log del dispositivo o binari proprietari.

## Licenze e formato

I manifest e la documentazione originale di questo repository sono distribuiti con [Apache License 2.0](LICENSE). I repository acquisiti mantengono le loro licenze; questa licenza non modifica quella del kernel o dei moduli.

La struttura XML segue il [formato ufficiale di `repo`](https://gerrit.googlesource.com/git-repo/+/HEAD/docs/manifest-format.md). La verifica locale controlla XML, percorsi e coerenza dei commit nel lock; il download con `repo sync` e la compilazione Linux devono ancora essere eseguiti.
