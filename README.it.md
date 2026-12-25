<div align="center">

<img src="img/icon.png" width="120" alt="">

# Apex

**La tua valle, le tue regole.**

Server manager per The Isle: Evrima. Gratis, per Windows e Linux.

[**Scarica**](https://github.com/xSpartan155x/apex-server-manager/releases/latest) · [Sito](https://xspartan155x.github.io/apex-server-manager/) · [English](README.md) · [Offrimi un caffè](https://ko-fi.com/xspartan155x)

<img src="img/home-it.webp" alt="Pagina del server">

</div>

Apex gestisce i server di The Isle Evrima. Scegli quali dinosauri si possono giocare, quanto crescono in fretta e chi comanda.

## Cosa fa

- **Specie giocabili**: accendi e spegni i dinosauri con un clic, anche a server acceso.
- **Crescita**: da cucciolo ad adulto alla velocità che preferisci.
- **Admin, VIP e ammessi**: scegli il ruolo di chi è in gioco da un menu.
- **Backup automatici**: a intervalli e sempre prima di un aggiornamento. Si ripristinano con un clic.
- **Si rialza da solo**: dopo un crash il server riparte, con un limite ai tentativi. Prima di fermarsi salva sempre.
- **Aggiornamenti e riavvii**: scegli gli orari. Chi sta giocando viene avvisato prima, se il gioco lo permette.
- **Porte senza mal di testa**: ti dice quali servono, cosa le blocca e come sistemarle. Chiede sempre prima di aprirle.
- **Pannello web**: gestisci il server dal telefono, con utenti e ruoli. Su Windows è spento finché non lo accendi.
- **Semplice o avanzata**: poche scelte chiare, oppure ogni impostazione. In italiano e inglese, tema chiaro e scuro.

## Schermate

<table>
<tr><td width="50%"><img src="img/rules-it.webp" alt="Regole spiegate"><br><b>Regole spiegate</b></td><td width="50%"><img src="img/backups-it.webp" alt="Backup"><br><b>Backup</b></td></tr>
<tr><td width="50%"><img src="img/auto-it.webp" alt="Orari automatici"><br><b>Orari automatici</b></td><td width="50%"><img src="img/connections-it.webp" alt="Porte e pannello web"><br><b>Porte e pannello web</b></td></tr>
<tr><td width="50%"><img src="img/create-it.webp" alt="Creazione guidata"><br><b>Creazione guidata</b></td><td width="50%"><img src="img/options-it.webp" alt="Opzioni"><br><b>Opzioni</b></td></tr>
<tr><td width="50%"><img src="img/people-it.webp" alt="Persone"><br><b>Persone</b></td><td width="50%"><img src="img/species-it.webp" alt="Specie giocabili"><br><b>Specie giocabili</b></td></tr>
<tr><td width="50%"><img src="img/growth-it.webp" alt="Crescita"><br><b>Crescita</b></td></tr>
</table>

<div align="center"><img src="img/phone-it.webp" width="280" alt="Pannello web dal telefono"><br><b>Il pannello web, dal telefono</b></div>

## Installare

**Windows 10 / 11**

1. Scarica `Apex-1.0.1-Setup.exe` dalla [pagina delle versioni](https://github.com/xSpartan155x/apex-server-manager/releases/latest).
2. Aprilo. L’installer non è firmato, quindi Windows può mostrare un avviso: controlla che l’impronta SHA-256 sia quella scritta nella versione, poi scegli **Ulteriori informazioni** e **Esegui comunque**.
3. La guida crea il server e scarica tutto dalle fonti ufficiali.

**Linux** (x86_64, systemd)

```
tar -xzf apex-1.0.1-linux.tar.gz
cd apex-1.0.1-linux
sudo ./install.sh
```

Alla fine compaiono l’indirizzo del pannello e un codice per creare il primo amministratore.

**Aggiornamenti**: su Windows il programma ti dice quando esce una versione nuova e la installa quando premi, salvando prima i mondi. Su Linux ti mostra il comando da copiare. Un aggiornamento obbligatorio, per esempio per la sicurezza, serve per continuare a usarlo. Chi ha la 1.0.0 deve scaricare la 1.0.1 a mano, una volta sola.

Per il server servono circa 12 GB liberi su disco e 12 GB di RAM.

## Porte

| Porta | A cosa serve | Va aperta? |
|---|---|---|
| 7777 UDP | Gioco | Sì |
| 10000 TCP | Coda | Solo se accendi la coda |
| 8888 TCP | Comandi remoti (RCON) | No, mai |
| 8605 TCP | Pannello web | Solo se vuoi usarlo da fuori |

Più server usano porte diverse, scelte in automatico: le trovi in Connessioni.

## Dati e privacy

Apex non invia dati a chi lo sviluppa. Chiede solo a GitHub se c’è una versione nuova. Server, impostazioni e backup restano sul tuo computer, password e token sono cifrati. Disinstallare non cancella server e backup. [Privacy e note legali](https://xspartan155x.github.io/apex-server-manager/privacy.html)

## Sostienilo

Le donazioni sono facoltative. [Offrimi un caffè su Ko-fi](https://ko-fi.com/xspartan155x)

## Licenza

Gratis da usare. Il codice sorgente non è pubblico: qui trovi installer, documentazione e segnalazioni. Vedi [LICENSE.txt](LICENSE.txt). Immagini del gioco e proprietari: [PHOTOS.md](PHOTOS.md).

Progetto indipendente, non affiliato né approvato da Afterthought LLC. The Isle è un marchio dei rispettivi proprietari.
