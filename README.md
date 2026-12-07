# Master Delivery

[English](#english) | [Italiano](#italiano)

## English

A historical website for Master Delivery, a food-sector company. The project remained in development and was never published. The repository contains a customized landing page presenting the company, services and product brands, along with a reservation form and associated frontend assets.

### Project contents

- `index.html` — main page with company, service and brand sections.
- `css/`, `js/`, `images/` and `fonts/` — page styling, scripts and visual assets.
- `form.php` — intended email handler for the reservation form.
- `scarica.html` — reservation-related page.
- `blackolives-placeholder/` and `documentation/` — original theme example and documentation.

The site incorporates the **Black Olive** restaurant template and third-party frontend libraries, including Bootstrap and jQuery. The template documentation is included in this repository; check the applicable rights and licenses before reusing its code or assets.

### Preview the page

To preview the HTML and assets from the repository root:

~~~sh
python3 -m http.server 8000
~~~

Open `http://localhost:8000/`. This static preview does not execute PHP.

### Current state

This is a historical snapshot with placeholder content and older dependencies. The reservation handler currently has a PHP syntax error (detected with `php -l`), so the form cannot be relied on in its present state. It also requires a PHP environment and mail configuration; review validation and security before any deployment. No live form submission or deployment was tested during this documentation review.

## Italiano

Versione storica del sito di Master Delivery, azienda del settore alimentare. Il progetto è rimasto in fase di sviluppo e non è mai stato pubblicato. Il repository contiene una landing page personalizzata con sezioni dedicate all'azienda, ai servizi e ai marchi, oltre a un modulo di prenotazione e alle risorse frontend.

### Contenuto del progetto

- `index.html` — pagina principale con sezioni aziendali, servizi e marchi.
- `css/`, `js/`, `images/` e `fonts/` — stili, script e risorse visive.
- `form.php` — gestore previsto per l'invio email del modulo di prenotazione.
- `scarica.html` — pagina relativa alla prenotazione.
- `blackolives-placeholder/` e `documentation/` — esempio e documentazione del tema originale.

Il sito incorpora il template per ristoranti **Black Olive** e librerie frontend di terze parti, tra cui Bootstrap e jQuery. La documentazione del template è inclusa nel repository; verifica diritti e licenze applicabili prima di riutilizzare codice o risorse.

### Anteprima della pagina

Per visualizzare HTML e risorse dalla cartella principale del repository:

~~~sh
python3 -m http.server 8000
~~~

Apri `http://localhost:8000/`. Questa anteprima statica non esegue PHP.

### Stato attuale

Questa versione storica contiene testi segnaposto e dipendenze datate. Il gestore delle prenotazioni presenta attualmente un errore di sintassi PHP, rilevato con `php -l`, quindi il modulo non è affidabile nello stato attuale. Richiede inoltre un ambiente PHP e una configurazione di posta; verifica validazione e sicurezza prima della pubblicazione. Durante questa revisione della documentazione non sono stati testati invii reali o deployment.
