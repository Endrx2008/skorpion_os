<div align="center">

# Skorpion OS

**Una distribuzione Linux leggera con un'IA locale integrata: il tuo maggiordomo, non il tuo padrone.**

[Sito](https://skossite.pages.dev) · [Download](https://sourceforge.net/projects/skos/files/) · [Wiki PN LUG](https://wiki.pnlug.it/index.php?title=Sperimentare_con_Skorpion_OS#Link_al_progetto) · [Instagram](https://www.instagram.com/skorpion.os/) · [Ko-fi](https://ko-fi.com/I3X828AUUL)

*English: [README.md](README.md)*

</div>

---

## Cos'è Skorpion OS?

Skorpion OS è una distribuzione Linux open source con un assistente IA integrato, **SKAI**, basato su
**[Ollama](https://ollama.com)**. L'IA fa parte del sistema, non è un programma a parte: ogni app e
componente SKAI parla con lo stesso modello locale, quindi tutto gira **sul tuo computer**: niente cloud,
niente account, nessun dato inviato a server esterni.

L'IA lavora *con* te, non *al posto tuo*. Si occupa del lavoro d'ufficio e dell'uso quotidiano del computer
per lasciarti più tempo per ciò che conta: arte, cultura, le tue idee. Skorpion OS vuole insegnare a chi
inizia e dare potere agli esperti. E se l'IA non la vuoi, SKAI Manager la spegne.

**Versione attuale: 4.0** · Presente su [DistroWatch](https://distrowatch.com/table.php?distribution=skorpion)

## Filosofia

- **L'IA come maggiordomo, non come padrone**: aiuta, non prende il controllo
- **La privacy è un diritto**: modelli locali, dati locali
- **Tante basi, nessun limite**: basi e desktop diversi, scegli tu
- **Leggero e libero**: un sistema che rispetta il tuo hardware e la tua libertà
- **Open source per scelta**

Skorpion OS è contro l'IA che rende pigri e contro l'IA che sostituisce gli artisti.

## Edizioni

| Edizione | Base | Desktop | Dimensione | Ideale per |
|---|---|---|---|---|
| **Cinnamon** | Debian | Cinnamon | 3,9 GB | Desktop completo, consigliata per la prima installazione |
| **Lite** | Debian | i3 | 3,6 GB | Hardware datato o una base minima |
| **Mantis** | Arch | Hyprland | 3,1 GB | Rolling release con un compositor a tiling |

Ogni edizione parte con la procedura guidata di SKAI, che installa Ollama e il modello che scegli, e
include tutta la suite SKAI: SKAI Manager (Alt + F9) e i componenti per Firefox,
Thunderbird e LibreOffice. Lite e Mantis aggiungono il launcher Skorpion (Alt + F1) con la multicalcolatrice
e la guida (Alt + F3); Cinnamon tiene il suo menu. La sessione
live parte senza password. ISO e checksum sono su [SourceForge](https://sourceforge.net/projects/skos/files/).

Le app di una ISO sono le versioni pronte nel momento in cui è stata creata. Nei loro repository possono
esserci aggiornamenti più recenti, che arrivano in Skorpion OS con la versione successiva; le app che hanno
una release si possono anche aggiornare a mano, come spiega ciascun repository.

## Requisiti

I requisiti dipendono dall'edizione (Lite, Cinnamon o Mantis) e dal modello IA scelto, oppure dall'uso
del sistema senza IA. Si vedono sul sito, dove puoi scegliere la tua combinazione:
**[requisiti di Skorpion OS](https://skossite.pages.dev/ita#requirements)**.

Sui computer meno potenti si possono scegliere nella procedura guidata modelli più piccoli (fino a
qwen2.5:3b). La ricerca web (DuckDuckGo) serve solo a cercare informazioni, mai a elaborare i tuoi dati.

## L'ecosistema SKAI

| Repository | Cos'è | Come si ottiene |
|---|---|---|
| [skai_manager](https://github.com/Endrx2008/skai_manager) | procedura guidata di SKAI e SKAI Manager: modelli, acceso/spento, PC remoto | nella ISO |
| [launcher](https://github.com/Endrx2008/launcher) | launcher Skorpion con chat SKAI, multicalcolatrice, guida (Lite, Mantis) | nella ISO |
| [sk_notes](https://github.com/Endrx2008/sk_notes) | note in Markdown per PC e Android, e SKAI_ Memory, la memoria condivisa da tutte le app SKAI (in sviluppo) | [release](https://github.com/Endrx2008/sk_notes/releases/latest): .deb, pacchetto Arch, APK |
| [sk_images](https://github.com/Endrx2008/sk_images) | galleria di foto: SKAI descrive le immagini e le trova per quello che contengono | dal [repository](https://github.com/Endrx2008/sk_images/blob/main/README.it.md#installazione): `install.sh` |
| [sk_office](https://github.com/Endrx2008/sk_office) | SKAI per LibreOffice: Writer, Calc e Math | [release](https://github.com/Endrx2008/sk_office/releases/latest): .oxt |
| [sk_mail](https://github.com/Endrx2008/sk_mail) | SKAI per Thunderbird: posta e calendario | [release](https://github.com/Endrx2008/sk_mail/releases/latest): .xpi |
| [skaifox](https://github.com/Endrx2008/skaifox) | SKAI per Firefox: cerca, apre e legge pagine | [release](https://github.com/Endrx2008/skaifox/releases/latest): .xpi |

Anche in copia su [GitLab](https://gitlab.com/Endrx2008).

## Questo repository

Materiale generale del progetto, non il codice delle app (ogni app ha il suo repository, vedi sopra).

| Percorso | Cos'è |
|---|---|
| `system-images/skorpion_logo/` | il logo di Skorpion OS: `skorpion_logo.svg`, `skorpion_logo_white.svg`, con il nome (`skorpion_logo_name.svg`) e l'icona del menu (`menu.png`) |
| `system-images/wallpaper4.png`, `wallpaper4-1.png` | sfondi della versione attuale |
| `ventoy_theme/sk_vnt_theme.7z` | **sk_vnt_theme**, il tema del menu di avvio per una chiavetta [Ventoy](https://www.ventoy.net): estrailo nella radice della prima partizione della chiavetta (aggiunge `ventoy/ventoy.json` e `ventoy/sk_vnt_theme/`, 1920×1080). Basato su ventoy-pop di Diego Duarte, vedi `CREDITS` nel tema |
| `grub_theme/skorpion-grub-theme.tar.gz` | il **tema di GRUB** di Skorpion OS: sfondo `wallpaper4.png`, il menu al centro in un riquadro semitrasparente, lo scorpione bianco accanto a ogni voce Skorpion (anche i kernel vecchi), una finestra bianca accanto a Windows, un ingranaggio accanto a *UEFI Firmware Settings*, **Restart** (riavvia, tasto R) e **Shut down** (spegni, tasto S) in fondo alla lista, con icone grigie più piccole. Estrailo e lancia `sudo sh install.sh` (`--remove` per tornare al menu di Debian); il `README.txt` dentro spiega cosa cambia |
| `plymouth_theme/skorpion-plymouth-theme.tar.gz` | il **tema di Plymouth** (schermata di avvio) di Skorpion OS, abbinato al tema di GRUB: lo stesso sfondo, lo scorpione bianco al centro con un alone arancione che pulsa e un anello di caricamento arancione sotto. Si installa con `sudo tar xzf skorpion-plymouth-theme.tar.gz -C /usr/share/plymouth/themes` e `sudo plymouth-set-default-theme -R skorpion-viola` |
| `lightdm_theme/skorpion-lightdm-theme.tar.gz` | il **tema di LightDM** (schermata di login, lightdm-gtk-greeter) di Skorpion OS, abbinato ai temi di GRUB e Plymouth: lo sfondo di GRUB con il logo dello scorpione e la scritta arancione "SKORPION OS", il riquadro di login e la finestra di spegnimento nello stesso riquadro scuro con il bordo arancione, DejaVu Sans Mono, lo scorpione di Plymouth come immagine utente predefinita. Si installa con `tar xzf skorpion-lightdm-theme.tar.gz` e `sudo sh skorpion-lightdm-theme/install.sh` |

**Licenza:** le immagini, il tema Ventoy, il tema di GRUB, il tema di Plymouth e il tema di LightDM di questo repository sono rilasciati sotto GPL-3.0-or-later (vedi
[LICENSE](LICENSE)). Skorpion OS è un insieme di molti programmi: ognuno mantiene la propria licenza, e le
app SKAI sono GPL-3.0-or-later nei loro repository.

## Roadmap

**Fatto**
- ISO Cinnamon, Lite e Mantis
- Procedura guidata di SKAI e SKAI Manager · launcher · skaifox · sk_office · sk_mail

**In corso**
- **SKAI_ Memory**, la memoria condivisa dalle app · **sk_notes** per PC e Android (promemoria, widget Android, disegno nei canvas)
- **flowforge**: app store per creare le tue app con il vibe coding
- **sk_images**: ricerca di immagini con l'IA

**In programma**
- **skai-finetune**: fine-tuning del modello per un'integrazione più precisa

## Contribuire

Skorpion OS è sviluppato da un solo manutentore, e **cerchiamo collaboratori!** L'aiuto serve soprattutto per:

- i moduli SKAI e la memoria condivisa tra le app
- plugin per programmi esistenti
- backend Python e integrazione con il desktop
- la creazione delle ISO
- l'estensione per il browser

Apri una issue, manda una pull request, o vieni agli incontri del [PN LUG](https://pnlug.it) a Pordenone,
ogni martedì sera. Puoi anche sostenere il progetto su [Ko-fi](https://ko-fi.com/I3X828AUUL).

---

<div align="center">

Realizzato da **Enrico Miot (EndrX)**, fondatore e manutentore

</div>
