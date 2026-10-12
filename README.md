# OpWatch-Os manifests

Manifest Android `repo` per organizzare i sorgenti del **OnePlus Watch 3 43 mm, OPWE242**. `aosp.xml` contiene il manifest pubblico completo di Android 17 r1; `opwatch.xml` aggiunge i repository del dispositivo e sostituisce 20 componenti platform con i repository OpWatch-Os modificabili. `kernel.xml` acquisisce le due pubblicazioni ufficiali OnePlus relative ad A.123 / Wear OS 5, fissate a commit precisi. I repository conservano codice e licenze upstream; Connectivity è importato come snapshot, con le differenze documentate sotto.

I sorgenti servono allo sviluppo del port. Un prodotto OPWE242 completo, i componenti proprietari Wear OS, una ROM compilata e un percorso di installazione non sono ancora disponibili. La versione dei sorgenti kernel pubblicati è **Linux 5.15.167**; il dispositivo A.165 osservato usa **5.15.185**, quindi la corrispondenza con il kernel corrente e la compatibilità dei moduli restano da verificare.

## Acquisire Android 17 completo

`aosp.xml` conserva tutti i **1.087 progetti** del manifest ufficiale al commit `5bc9a7ce1cd78dd53613bbfd0ebf506e1e4adb0f`. Le revisioni dei progetti sono il tag `refs/tags/android-17.0.0_r1`; i singoli commit non sono stati risolti indipendentemente. Il gruppo predefinito comprende 1.084 progetti: tre sono marcati `notdefault`. Provenienza, hash e modifica del solo URL remoto sono in [UPSTREAM-NOTICE.md](UPSTREAM-NOTICE.md) e `sources.lock.json`; [aosp17-project-catalog.json](aosp17-project-catalog.json) elenca tutti i componenti.

Con Git, Python 3 e `repo` installati, da una directory vuota su Linux:

```sh
mkdir -p ~/opwatch-aosp
cd ~/opwatch-aosp
repo init -u https://github.com/OpWatch-Os/manifests -b main -m aosp.xml
repo sync -c -j4
```

Il download AOSP completo richiede molte risorse: predisporre il sistema secondo i [requisiti di build Android](https://source.android.com/docs/setup/start/requirements). `repo sync` scarica il gruppo predefinito; per includere anche tutti i progetti `notdefault`, passare `-g all` a `repo init`.

Per lavorare sui componenti modificabili OpWatch-Os e sugli scaffold del dispositivo, usare il manifest integrato:

```sh
repo init -u https://github.com/OpWatch-Os/manifests -b main -m opwatch.xml
repo sync -c -j4
```

`platform.xml` sostituisce 20 progetti AOSP mantenendo percorsi, gruppi preesistenti e tutti i `copyfile`/`linkfile` originali, compresi quelli essenziali di `build/make`. I repository platform seguono il ramo modificabile `opwatchos-17.0`. Diciannove componenti partono direttamente dal commit canonico del tag Google Android 17 r1; Connectivity parte da un nuovo commit di importazione con lo stesso identico albero dei sorgenti canonici. Le due revisioni e la provenienza sono registrate nel lock.

`opwatch-pinned.xml` usa invece `platform-pinned.xml`, che fissa 19 componenti ai commit Google verificati e Connectivity al commit di importazione pubblicato con albero identico, e `local-pinned-manifest.xml`, che fissa i due scaffold device/vendor ai commit pubblicati. Gli altri progetti AOSP mantengono il tag ufficiale. Per un blocco immutabile dell'intero checkout, dopo una sincronizzazione riuscita esportare `repo manifest -r` e registrare anche tutti gli input esterni di build.

I progetti modificabili comprendono framework base/native/AV, runtime ART e bionic, build make/Soong/Blueprint, system core/SELinux/VINTF/HIDL, interfacce hardware, Settings, Permission, Connectivity, Bluetooth e mkbootimg. L'elenco preciso di 20 repository è in `sources.lock.json`. I 19 fork GitHub possono avere come parent un mirror pubblico della comunità: il parent non viene presentato come repository Google ufficiale. La corrispondenza della base deriva dai commit del tag Google.

Connectivity è uno **snapshot completo dei sorgenti**, non un mirror della storia Git. Il suo commit canonico Google è `347fbd34b368d19f0d87e908ea101eed3601a731`; i 3.017 file importati producono l'identico albero Git `3a9df5486bd2b0d48cf22a4df8b8e097d36da07d`. GitHub ha rifiutato la storia upstream perché contiene vecchi file JSON oltre il limite di 100 MB. Il commit pubblicato ha quindi una nuova identità e conserva i sorgenti e le licenze del rilascio, senza la storia upstream. Il mirror kernel `msm-extra` descritto sotto conserva invece la storia del suo ramo selezionato.

Per aggiungere soltanto gli scaffold a un checkout AOSP upstream, copiare `local-manifest.xml` da questo repository in `.repo/local_manifests/opwatch.xml`, poi eseguire `repo sync`. In questo caso non usare anche il wrapper `opwatch.xml`, perché definirebbe due volte gli stessi progetti. Con gli overlay di sviluppo usare i manifest normali, senza attivare `--use-superproject`: il superproject conservato in `aosp.xml` descrive la base Google, non i rami modificati OpWatch-Os.

I due repository aggiunti sono `android_device_oneplus_OPWE242` in `device/oneplus/OPWE242` e `android_vendor_oneplus_OPWE242` in `vendor/oneplus/OPWE242`. Seguono intenzionalmente `main`, un ramo modificabile. Contengono configurazioni sperimentali, descrittori pubblici e strumenti di sviluppo; non definiscono ancora un prodotto `lunch` completo. Il manifest integrato contiene 1.089 progetti dopo le 20 sostituzioni e l'aggiunta dei due scaffold. L'acquisizione dei sorgenti non è una compilazione o una verifica di avvio.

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

La base Android 17 `android-17.0.0_r1` è acquisibile con `aosp.xml`, separatamente dal workspace kernel. Il manifest conserva dipendenze, gruppi e link pubblicati da Google. AOSP e i sorgenti kernel pubblicati non forniscono automaticamente i componenti proprietari Google Wear OS o un prodotto OPWE242 completo.

Il port richiede ancora device tree Android del modello, contratti OEM e HAL, compatibilità ARM32/ARM64, grafica, SELinux, VINTF, AVB e stock corrispondente. Questi manifest non acquisiscono immagini stock, dati personali, credenziali, log del dispositivo o binari proprietari.

## Licenze e formato

I manifest di integrazione e la documentazione originale di questo repository sono distribuiti con [Apache License 2.0](LICENSE). `aosp.xml` deriva dal manifest ufficiale Google; la [provenienza](UPSTREAM-NOTICE.md) e le condizioni upstream restano applicabili. I repository acquisiti mantengono le loro licenze; la licenza dei nostri file non modifica quella del kernel, dei moduli o degli altri componenti.

La struttura XML segue il [formato ufficiale di `repo`](https://gerrit.googlesource.com/git-repo/+/HEAD/docs/manifest-format.md). La verifica locale controlla XML, percorsi e coerenza dei commit nel lock; il download con `repo sync` e la compilazione Linux devono ancora essere eseguiti.
