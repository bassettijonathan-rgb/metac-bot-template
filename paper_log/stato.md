# Registro di prova: previsioni di Claude contro il mercato

Aggiornato: 2026-12-30T19:45:33Z (UTC). Solo su carta, nessuna operazione reale o demo.
Catena di controllo del registro: integra.

## Pista A: eventi con probabilità di mercato (mercati di previsione)

- Casi chiusi che contano: 1. Aperti: 0. Annullati: 0. Chiusi ma esclusi dal punteggio (prezzo già visto): 0.
- Errore medio (Brier, più basso è meglio): Claude 0.292, mercato 0.001.
- Scommesse su carta (solo quando lo scarto è di almeno 10 punti): 1, vinte 0, risultato netto -0.04 (contratti da 1).
- Giudizio: troppo presto: 1 casi chiusi su 50 necessari.

| Id | Evento | Data | Claude | Mercato | Esito | Scommessa |
|---|---|---|---|---|---|---|
| A-0001 | Inflazione USA di novembre (annua) sopra 4,1% | 2026-12-10 | 54% | 2% | no | -0.04 |

## Pista B: direzione del prezzo dopo l'evento (contro il 50%)

- Casi chiusi che contano: 26. Aperti: 5. Annullati: 0. Chiusi ma esclusi dal punteggio (prezzo già visto): 0.
- Errore medio (Brier, più basso è meglio): Claude 0.258, mercato 0.250.
- Differenza a favore di Claude, intervallo al 90%: da -0.021 a 0.004 (se comprende lo zero, può essere caso).
- Scommesse su carta (solo quando lo scarto è di almeno 10 punti): 0, vinte 0, risultato netto 0.00 (punti percentuali, senza leva).
- Direzione indovinata: 10 su 26. Confronto: comprare sempre avrebbe reso -28.28 punti percentuali.
- Giudizio: troppo presto: 26 casi chiusi su 50 necessari.

| Id | Evento | Data | Claude | Mercato | Esito | Scommessa |
|---|---|---|---|---|---|---|
| B-0001 | Disney sale il giorno della trimestrale | 2026-11-17 | 45% | 50% | no (-1.48%) |  |
| B-0002 | Nvidia sale il giorno dopo la trimestrale | 2026-11-18 | 55% | 50% | no (-2.90%) |  |
| B-0003 | Target sale il giorno della trimestrale | 2026-11-18 | 43% | 50% | sì (+4.01%) |  |
| B-0004 | Walmart sale il giorno della trimestrale | 2026-11-19 | 55% | 50% | no (-1.04%) |  |
| B-0005 | Home Depot sale il giorno della trimestrale | 2026-11-17 | 47% | 50% | no (-2.45%) |  |
| B-0006 | Alibaba sale il giorno della trimestrale | 2026-11-19 | 53% | 50% | no (-1.26%) |  |
| B-0007 | Zoom sale il giorno dopo la trimestrale | 2026-11-24 | 56% | 50% | sì (+2.75%) |  |
| B-0008 | Analog Devices sale il giorno della trimestrale | 2026-11-24 | 52% | 50% | no (-17.37%) |  |
| B-0009 | Medtronic sale il giorno della trimestrale | 2026-11-24 | 47% | 50% | no (-4.56%) |  |
| B-0010 | Best Buy sale il giorno della trimestrale | 2026-11-24 | 42% | 50% | sì (+2.70%) |  |
| B-0011 | Dell sale il giorno dopo la trimestrale | 2026-11-25 | 48% | 50% | sì (+0.60%) |  |
| B-0012 | Deere sale il giorno della trimestrale | 2026-11-25 | 44% | 50% | sì (+4.44%) |  |
| B-0013 | CrowdStrike sale il giorno dopo la trimestrale | 2026-12-02 | 47% | 50% | sì (+2.70%) |  |
| B-0014 | Salesforce sale il giorno dopo la trimestrale | 2026-12-03 | 48% | 50% | no (-4.93%) |  |
| B-0015 | Snowflake sale il giorno dopo la trimestrale | 2026-12-03 | 52% | 50% | no (-5.07%) |  |
| B-0016 | S&P 500 sale il giorno del dato sull'occupazione | 2026-12-04 | 52% | 50% | no (-1.50%) |  |
| B-0017 | Adobe sale il giorno dopo la trimestrale | 2026-12-10 | 45% | 50% | no (-1.96%) |  |
| B-0018 | Broadcom sale il giorno dopo la trimestrale | 2026-12-10 | 47% | 50% | sì (+1.99%) |  |
| B-0019 | AutoZone sale il giorno della trimestrale | 2026-12-08 | 50% | 50% | no (-6.74%) |  |
| B-0020 | Synopsys sale il giorno dopo la trimestrale | 2026-12-09 | 48% | 50% | sì (+8.94%) |  |
| B-0021 | Costco sale il giorno dopo la trimestrale | 2026-12-11 | 47% | 50% | no (-1.64%) |  |
| B-0022 | Oracle sale il giorno dopo la trimestrale | 2026-12-15 | 48% | 50% | sì (+9.86%) |  |
| B-0023 | Nike sale il giorno dopo la trimestrale | 2026-12-18 | 48% | 50% | no (-6.64%) |  |
| B-0024 | Accenture sale il giorno della trimestrale | 2026-12-17 | 46% | 50% | no (-3.13%) |  |
| B-0025 | Micron sale il giorno dopo la trimestrale | 2026-12-18 | 52% | 50% | no (-6.21%) |  |
| B-0026 | Carnival sale il giorno della trimestrale | 2026-12-18 | 53% | 50% | sì (+6.51%) |  |
| B-0027 | Conagra sale il giorno della trimestrale | 2027-01-06 | 45% | 50% | aperto |  |
| B-0028 | Constellation Brands sale il giorno dopo la trimestrale | 2027-01-07 | 47% | 50% | aperto |  |
| B-0029 | Jefferies sale il giorno dopo la trimestrale | 2027-01-07 | 51% | 50% | aperto |  |
| B-0030 | Lamb Weston sale il giorno della trimestrale | 2027-01-07 | 49% | 50% | aperto |  |
| B-0031 | TD Synnex sale il giorno della trimestrale | 2027-01-07 | 53% | 50% | aperto |  |

\* previsione fatta dopo aver già visto il prezzo di mercato: resta in elenco ma non entra nel punteggio.

Fine della prova: 2027-02-15, oppure prima se entrambe le piste arrivano a 50 casi chiusi.
