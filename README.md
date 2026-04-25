# ZC-210-Italian-Language-Pack
Pack di localizzazione completo per Zen Cart 2.1.0+ in lingua italiana.
Mantainer: zencartitalia - https://www.Zen-Cart.it
Basato sul pack spagnolo di [torvista](https://github.com/torvista/Zen_Cart-Spanish_Language_Pack)
Compatibile con: Zen Cart 2.1.0+

---

## Contenuto

- Pack lingua italiana completo — storefront e pannello admin
- Plugin ItalianFiscalFields — Codice Fiscale, Partita IVA, SDI, PEC
- Template override — registrazione, modifica account, contattaci con GDPR
- Dati di localizzazione — 107 province, aliquote IVA, euro, stati ordine
- Plugin tradotti — DisplayLogs, POSM, PayPalRestful, ScanAdditionalImages, SystemInspection

---

## Installazione

### Passo 1 — Copia file

Copia nella root Zen Cart sovrascrivendo i file esistenti:

    includes/        → [root]/includes/
    ADMIN_FOLDER/    → [tua_cartella_admin]/
    zc_plugins/      → [root]/zc_plugins/
    zc_install/      → [root]/zc_install/

> Rinomina ADMIN_FOLDER con il nome della tua cartella admin prima di copiare.

### Passo 2 — Dati database

Admin → Strumenti → Installa patch SQL

Incolla il contenuto di `docs/italian_data.sql` e clicca Esegui.

Installa: lingua italiana, euro, 107 province, stati ordine, aliquote IVA 4/5/10/22%, localizzazione.

> Eseguire UNA SOLA VOLTA.

### Passo 3 — Plugin ItalianFiscalFields

Admin → Moduli → Gestione Plugin → ItalianFiscalFields → Installa → Abilita

### Passo 4 — Attivazione

Admin → Localizzazione → Lingue — verifica presenza Italiano
Admin → Localizzazione → Valute — imposta Euro come default
Admin → Strumenti → Cache del sito — svuota cache

---

## Campi Fiscali (ItalianFiscalFields)

Configurabili da Admin → Configurazione → Impostazioni Fiscali IT

| Campo          | Formato                        |
|----------------|--------------------------------|
| Codice Fiscale | 16 caratteri alfanumerici      |
| Partita IVA    | 11 cifre (con/senza pref. IT)  |
| Codice SDI     | 7 caratteri alfanumerici       |
| PEC            | Indirizzo email certificato    |

---

## Compatibilità

| Versione Zen Cart | Stato            |
|-------------------|------------------|
| 2.1.0             | Testato          |
| 2.1.x             | Compatibile      |
| 2.2.0 beta        | Non testato      |
| < 2.0             | Non supportato   |

---

## Licenza

GNU Public License V2.0 — http://www.zen-cart.com/license/2_0.txt
