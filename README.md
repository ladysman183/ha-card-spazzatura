<p align="center"><img src="spazzatura.gif" width="420" alt="Card raccolta differenziata animata"></p>

# 🗑️ Card Raccolta Differenziata per Home Assistant

**Una card per la dashboard di Home Assistant che ti dice cosa buttare domani**, ti manda una notifica la sera prima e ti mostra i prossimi ritiri. Funziona con il calendario di qualsiasi comune italiano: basta modificare un solo file.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ladysman183)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.8%2B-41BDF5?logo=homeassistant&logoColor=white)
![HACS](https://img.shields.io/badge/HACS-button--card-orange)
![Licenza MIT](https://img.shields.io/badge/licenza-MIT-green)

> 🇬🇧 *English summary at the bottom.*

---

## ✨ Cosa fa

| | |
|---|---|
| 🗓️ **Domani** | Mostra cosa passa domani (Umido, Secco, Plastica, Carta, Vetro, Verde) con colore e icona |
| 🖼️ **Immagine dei bidoni** | Cambia da sola: un bidone, due bidoni insieme oppure "niente da buttare" |
| 📅 **Prossime scadenze** | I due ritiri successivi con giorno e data, calcolati dal calendario |
| 🔔 **Notifica serale** | Alle 20:00 ti avvisa sul telefono, solo se domani passa qualcosa |
| 👆 **Tocca quando è fuori** | Tocchi la card quando hai portato fuori il bidone e il promemoria si spegne |
| ⚙️ **Un solo file da modificare** | Tutto il calendario del tuo comune sta in `custom_templates/spazzatura.jinja` |

---

## 📋 Indice
1. [Cosa serve](#-cosa-serve)
2. [Installazione passo passo](#-installazione-passo-passo)
3. [Adattarla al tuo comune](#-adattarla-al-tuo-comune)
4. [Problemi frequenti](#-problemi-frequenti)
5. [Altri progetti](#-altri-progetti)

---

## 🧰 Cosa serve
- **Home Assistant** 2024.8 o più recente
- **[button-card](https://github.com/custom-cards/button-card)** installata da **HACS**
- Un modo per copiare file nella cartella `/config`: l'add-on **File editor** o **Studio Code Server**
- Facoltativo: l'**app Home Assistant** sul telefono per ricevere la notifica

---

## 🚀 Installazione passo passo

### 1️⃣ Copia le immagini dei bidoni
Crea la cartella `/config/www/` se non esiste e copiaci dentro **queste 8 immagini** con lo stesso nome:

| File | Quando appare |
|---|---|
| `bin_umido1.png` | Umido (o Verde) |
| `bin_secco1.png` | Secco |
| `bin_plastica1.png` | Plastica |
| `bin_carta1.png` | Carta |
| `bin_vetro1.png` | Vetro |
| `bin_plastica_umido1.png` | Plastica + Umido insieme |
| `bin_secco_umido1.png` | Secco + Umido insieme |
| `bin_neutro3.png` | Niente da buttare |

> Se la cartella `www` l'hai appena creata, **riavvia Home Assistant**, altrimenti le immagini non si vedono.

### 2️⃣ Copia il calendario
Crea la cartella `/config/custom_templates/` e copiaci il file **[spazzatura.jinja](./custom_templates/spazzatura.jinja)**.

Poi vai in **Strumenti per sviluppatori → YAML** e premi **Template personalizzati di Jinja2** (ricarica), oppure riavvia Home Assistant.

### 3️⃣ Crea i due sensori
**Impostazioni → Dispositivi e servizi → Aiutanti → Crea aiutante → Template → Modella un sensore**

| Nome | Modello di stato da incollare |
|---|---|
| `Spazzatura Domani` | contenuto di **[sensor.yaml](./sensor.yaml)** |
| `Spazzatura Prossimi Ritiri` | contenuto di **[sensor_prossimi.yaml](./sensor_prossimi.yaml)** |

Devono nascere le entità `sensor.spazzatura_domani` e `sensor.spazzatura_prossimi_ritiri`.

### 4️⃣ Crea l'interruttore del promemoria
**Aiutanti → Crea aiutante → Interruttore (input booleano)**
Nome: `Spazzatura da Portare Fuori` → entità `input_boolean.spazzatura_da_portare_fuori`

### 5️⃣ Crea l'automazione
**Impostazioni → Automazioni e scene → Crea automazione → ⋮ → Modifica in YAML**, incolla **[automation.yaml](./automation.yaml)** e salva.

Per mandare la notifica a un solo telefono, sostituisci `notify.notify` con il tuo, ad esempio `notify.mobile_app_iphone_di_mario`.

### 6️⃣ Aggiungi la card
Nella dashboard: **✏️ Modifica → Aggiungi scheda → Manuale**, incolla **[card.yaml](./card.yaml)** e salva.

---

## 🏘️ Adattarla al tuo comune
Apri `custom_templates/spazzatura.jinja`: le righe da modificare sono segnate con **MODIFICA QUI**.

```jinja
{%- if g == 0 -%}          {# 0 = lunedì, 1 = martedì ... 6 = domenica #}
  {{- 'Umido' if settimana_a else 'Umido e Secco' -}}
{%- elif g == 3 -%}        {# giovedì #}
  {{- 'Umido e Verde' if settimana_a else 'Umido, Plastica e Verde' -}}
```

- **Ogni settimana:** scrivi semplicemente il nome, ad esempio `{{- 'Umido' -}}`
- **Settimane alterne:** usa `settimana_a`, e in `RIF_ALTERNE` metti la data di un lunedì di riferimento
- **Ogni 4 settimane** (es. il vetro): imposta `RIF_VETRO` e `OGNI_QUANTE_SETTIMANE_VETRO`
- **Nomi da usare:** `Umido`, `Secco`, `Plastica`, `Carta`, `Vetro`, `Verde`. La card riconosce queste parole per scegliere colore e immagine. Per i giorni senza ritiro scrivi `Nessuno`.

Per controllare, vai in **Strumenti per sviluppatori → Modello** e scrivi:
```jinja
{% from 'spazzatura.jinja' import raccolta, prossimi %}
Domani: {{ raccolta(1) }} — Dopodomani: {{ raccolta(2) }}
Prossimi: {{ prossimi(4) }}
```

---

## ❓ Problemi frequenti

**Le immagini non si vedono.** Controlla che i nomi siano esatti (attenzione a maiuscole e spazi) e che siano in `/config/www/`. Se hai appena creato la cartella, riavvia Home Assistant.

**Il sensore dice "Non disponibile".** Il file `spazzatura.jinja` non è in `/config/custom_templates/`, oppure non hai ricaricato i template personalizzati (passo 2).

**"Prossime scadenze" è vuota.** Manca il sensore `sensor.spazzatura_prossimi_ritiri` (passo 3).

**Il badge "Automazione attiva" non compare.** L'automazione ha un nome diverso. Cambia la riga `automazione:` in cima alla card con il nome della tua.

**La notifica non arriva.** Prova l'automazione a mano (⋮ → Esegui azioni) e controlla che l'app Home Assistant abbia il permesso di inviare notifiche.

**Avevi la versione precedente?** Copia `spazzatura.jinja` (passo 2), sostituisci il modello di stato di "Spazzatura Domani" con quello nuovo, aggiungi il secondo sensore e sostituisci automazione e card.

---

## 🔗 Altri progetti
- ⏰ **[Ulanzi TC001 / AWTRIX NG + Home Assistant](https://github.com/ladysman183/ulanzi-awtrix-ng-home-assistant)**: mostra sull'orologio LED il bidone di domani con i colori giusti, usando lo stesso `sensor.spazzatura_domani`
- 💧 **[Contatore acqua smart](https://github.com/ladysman183/contatore-acqua-smart)**: i consumi d'acqua di casa in Home Assistant con un ESP32-C3
- 🌡️ **[Card temperature di casa](https://github.com/ladysman183/ha-card-temperature)**: tutte le temperature di casa in un pulsante animato, 4 stili
- 📬 **[Cassetta della posta smart](https://github.com/ladysman183/ha-card-posta)**: sai subito quando arriva la posta

---

## 🇬🇧 English summary
A Home Assistant dashboard card for Italian kerbside waste collection. It shows tomorrow's bins with colours and images, the next pickups, sends an evening reminder, and lets you tap the card once the bin is out. Requires [button-card](https://github.com/custom-cards/button-card) (HACS). Put your municipality's schedule in `custom_templates/spazzatura.jinja` (the lines marked `MODIFICA QUI`), then follow steps 1–6 above.

---

💬 **Domande?** Apri una [Issue](https://github.com/ladysman183/ha-card-spazzatura/issues) oppure scrivimi su [TikTok](https://www.tiktok.com/@ladysman183) · [YouTube](https://www.youtube.com/@ladysman183) · [Tutti i link](https://linktr.ee/ladysman183)

📄 Licenza [MIT](./LICENSE): puoi usarla, modificarla e condividerla liberamente.
