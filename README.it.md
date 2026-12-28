<h1 align="center"><a href="https://github.com/mdrzn/file-sharing/releases"><img align="right" height="20" src="https://shieldcn.dev/github/downloads-all/mdrzn/file-sharing.svg?split=true&amp;label=downloads" alt="Download delle release"></a> <a href="README.it.md" title="Italiano"><img align="right" width="22" height="22" src="https://github.githubassets.com/images/icons/emoji/unicode/1f1ee-1f1f9.png?v8" alt="IT"></a><a href="README.md" title="English"><img align="right" width="22" height="22" src="https://github.githubassets.com/images/icons/emoji/unicode/1f1ec-1f1e7.png?v8" alt="EN"></a>&nbsp; File Sharing</h1>

<p align="center">Un servizio leggero per condividere file temporanei sul tuo server. Trascina un file per ottenere un link che scade dopo qualche ora.<br>
Provalo su <a href="https://files.mdrzn.it"><b>files.mdrzn.it</b></a>.</p>

<p align="center">
<a href="https://files.mdrzn.it"><img src="docs/demo.webp" width="560" alt="Caricamento di tre file con evidenziazione durante il trascinamento, avanzamento per ogni file e pulsante per copiare il link"></a>
</p>

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![PHP 8.3](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite%20%7C%20MySQL%20%7C%20PostgreSQL-003B57?logo=sqlite&logoColor=white)

## Funzionalità

- **Trascina, incolla o scegli** — trascina uno o più file sulla pagina, incollali dagli appunti o selezionali con un clic. La pagina si illumina durante il trascinamento.
- **File grandi** — fino a 1 GiB per file: tutto ciò che supera gli 8 MiB viene inviato in chunk da 8 MiB, così supera il limite per richiesta di Cloudflare.
- **Link pronti all’uso** — ogni scheda mostra tipo, dimensioni e avanzamento del caricamento. Al termine trovi il link e il pulsante **Copy**. Con **Copy all links** li copi tutti.
- **Scadenza automatica** — i file e i relativi record vengono eliminati allo scadere del tempo configurato (8 ore su files.mdrzn.it). I caricamenti interrotti vengono rimossi dopo 24 ore.
- **Senza account** — nessuna registrazione e nessuno script di analisi.
- **Tema chiaro e scuro** — segue le impostazioni del sistema e funziona anche sul telefono.
- **API** — `curl -F "files[]=@file.png" https://files.mdrzn.it/upload` restituisce JSON, testo, CSV o HTML; configurazione ShareX sulla [pagina API](https://files.mdrzn.it/api.html).
- **Protezione dagli abusi** — filtri per estensione e tipo MIME, limiti facoltativi alla frequenza di caricamento e blocco dei file in base all’hash. Su files.mdrzn.it i file caricati sono serviti da un percorso separato con esecuzione degli script disabilitata.

<table>
<tr>
<td><img src="docs/screenshot-light.webp" alt="Tema chiaro"></td>
<td><img src="docs/screenshot-dark.webp" alt="Tema scuro"></td>
</tr>
</table>

## Auto-ospitamento

**Requisiti:** PHP 8.3 con Fileinfo, PDO e APCu; SQLite, MySQL o PostgreSQL; Node.js 20+ (o Bun), `make`, `jq`, `curl` e `pngquant` per il build.

```sh
git clone https://github.com/mdrzn/file-sharing.git && cd file-sharing
# edit src/config.json: domain, limits, expiry, paths, contacts
npm install
make build-prod BUN=node NODE=node NPM=npm
make install BUN=node NODE=node NPM=npm PHP=php8.3
```

Installa l’applicazione generata fuori dalla radice web ed esponi solo la cartella `public/`. Servi i file caricati da un percorso separato con l’esecuzione degli script disabilitata (per nginx vedi `src/static/nginxExamples/`). Esegui `checkExpire.php` periodicamente, ad esempio ogni 15 minuti con cron.

### Caricamenti grandi

Il browser invia file superiori a 8 MiB a `chunk.php` in frammenti sequenziali di 8 MiB; i file più piccoli vanno a `upload.php`. Ogni richiesta di frammento è multipart con `name`, `total` (byte), `offset` (byte), `chunk` e `id` (vuoto per la prima richiesta); continuare con il `id` restituito e il successivo `offset`. La risposta finale ha l'array usuale `files`, e il file assemblato passa le stesse verifiche MIME/estensione prima di essere pubblicato. I frammenti temporanei vivono accanto a `FILES_ROOT` in una directory privata `chunks/`.

Per supportare 1 GiB sul server di origine imposta `upload_max_filesize=1024M`, `post_max_size=1056M` e `max_input_time=3600` in PHP e `LimitRequestBody 1107296256` in Apache. Installa `chunk.php` accanto a `upload.php`.

## Supporto

Apri un problema su [github.com/mdrzn/file-sharing/issues](https://github.com/mdrzn/file-sharing/issues) o invia email a files@mdrzn.it.

## Crediti

File Sharing si basa su [Pomf](http://github.com/pomf/pomf), scritto da Emma Lejack & Go Johansson (nekunekus / nokonoko) con aiuto dalla comunità open source. Interfaccia e caricamenti frammentati da [mdrzn](https://github.com/mdrzn).

## Licenza

Software libero, rilasciato sotto la licenza GPL-3.0. Vedi `LICENSE`.
