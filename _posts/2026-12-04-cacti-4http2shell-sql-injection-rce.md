---
layout: post
title: "Analisi: Cacti 4HTTP2Shell - SQL Injection e RCE (GHSA-5x85-g4vc-gq53)"
date: 2026-12-04
categories: security
tags:
  - linux
  - web
  - rce
---

# Cacti: PoC pubblico per lo sfruttamento della catena "4HTTP2Shell"

**Impatto:** Gravita elevata (CVSS 3.1 8.8, impatto sistemico Critico 78.2) con possibile esecuzione remota di comandi arbitrari sui sistemi Cacti esposti o compromessi tramite utenti con i permessi richiesti.
**Vettore:** Network

### 1. Sintesi Tecnica
La catena di sfruttamento denominata "4HTTP2Shell" (o "4HTTP2ROOT") combina una vulnerabilità di tipo SQL injection (tracciata nell'advisory GHSA-5x85-g4vc-gq53) con l'esecuzione di comandi tramite il meccanismo di polling in tempo reale di Cacti. Il problema nasce dalla mancata validazione di parametri numerici del profilo utente prima del loro inserimento nella clausola SQL LIMIT e dalla successiva esecuzione del comando memorizzato nella configurazione del poller.

* **Acquisizione sessione e token CSRF:** L'attaccante accede a `auth_profile.php` senza credenziali. Se l'accesso guest e le relative funzionalità sono abilitate, Cacti associa la richiesta a una sessione guest e restituisce un token CSRF valido per quella sessione.
* **Avvelenamento del profilo e iniezione SQL:** Con la sessione guest e il token CSRF (oppure tramite un account autenticato con i permessi "View Graphs", realm 7, e "Update Profile", realm 20), l'attaccante invia una richiesta a `auth_profile.php?action=update_data` modificando `preview_graphs_per_page`. Sebbene il campo debba contenere un intero, viene accettata e salvata nella tabella `settings_user` una stringa arbitraria contenente istruzioni SQL.
* **Modifica del comando del poller:** Richiamando `graph_view.php?action=preview`, Cacti recupera il valore alterato di `preview_graphs_per_page` senza ri-validarlo come intero e lo concatena alla clausola SQL LIMIT. L'istruzione SQL iniettata sovrascrive il campo `arg1` di un record in `poller_item` con un comando di sistema controllato dall'attaccante.
* **Esecuzione tramite poller realtime:** L'attaccante richiede `graph_realtime.php?action=init` per avviare la generazione del grafico in tempo reale. Il poller legge `poller_item.arg1` e lo passa a `exec_poll()`, che invoca `popen()` eseguendo il comando nella shell del sistema con i privilegi dell'account del processo Cacti (tipicamente `www-data` o `apache`, oppure `root` in configurazioni non sicure).

### 2. Check di Perimetro ed Esposizione
* **Versioni software:** Istanze di Cacti versione 1.2.31 e precedenti.
* **Accesso guest e permessi:** La catena non autenticata 4HTTP2Shell / 4HTTP2ROOT richiede che l'accesso guest sia attivo e che le funzionalità coinvolte siano raggiungibili dall'utente guest. La vulnerabilità SQL injection sottostante è sfruttabile anche da utenti autenticati dotati dei permessi "View Graphs" (realm 7) e "Update Profile" (realm 20), inclusi nel set predefinito Normal User.
* **Esposizione di rete:** Interfaccia web di Cacti raggiungibile da reti non attendibili o da internet senza restrizioni di accesso.

### 3. Strategia di Remediation e Hardening
* **Patch e aggiornamenti:** Applicare alla versione 1.2.31 la patch di manutenzione pubblicata nell'advisory GHSA-5x85-g4vc-gq53 in attesa della versione 1.2.32 indicata dal vendor come risolutiva.
* **Disabilitazione accesso guest:** Disattivare l'accesso guest nella configurazione di Cacti.
* **Restrizione dei permessi:** Limitare o revocare il permesso "Update Profile" (realm 20) agli account non fidati e verificare gli utenti che possiedono contemporaneamente "View Graphs" (realm 7) e "Update Profile" (realm 20).
* **Segmentazione dell'accesso web:** Limitare l'accesso all'interfaccia web di Cacti alle sole reti amministrative fidate tramite VPN o elenchi di indirizzi consentiti.
* **Riduzione dei privilegi di esecuzione:** Verificare che web server e processi poller di Cacti girino su account di servizio dedicati con i privilegi minimi necessari, evitando l'esecuzione come `root`.
* **Verifica integrità e rotazione segreti:** Controllare la tabella `settings_user` e il campo `poller_item.arg1` per individuare alterazioni non autorizzate; in caso di sospetta compromissione, ruotare credenziali, community string SNMP, credenziali degli apparati, account di servizio e chiavi di autenticazione accessibili dal server.

### 4. Riferimenti Ufficiali e Bollettini Vendor
* **Riferimento Ufficiale:** [NVD NIST GHSA-5x85-g4vc-gq53](https://nvd.nist.gov/vuln/detail/GHSA-5x85-g4vc-gq53)
* **Cacti Vendor Advisory:** [GitHub Security Advisory GHSA-5x85-g4vc-gq53](https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53)
* **CSIRT Italia / ACN:** [Alert AL02/261130/CSIRT-ITA - Cacti: PoC pubblico per lo sfruttamento della catena "4HTTP2Shell"](https://www.acn.gov.it/portale/w/cacti-poc-pubblico-per-lo-sfruttamento-della-catena-4http2shell-)

### 5. Fonti e Referenze
* **Fonte Primaria:** [CSIRT Italia / ACN - Cacti: PoC pubblico per lo sfruttamento della catena "4HTTP2Shell"](https://www.acn.gov.it/portale/w/cacti-poc-pubblico-per-lo-sfruttamento-della-catena-4http2shell-)
* **Approfondimento:** [GitHub Cacti Advisory - GHSA-5x85-g4vc-gq53](https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53)

### 6. Indicatori di Compromissione (IoC)
Nessun indicatore di compromissione (IoC) rilevato nelle fonti analizzate.

### 7. Rilevamento e Tracce nei Sistemi
* **Log web del server (Apache / Nginx):** Cercare richieste HTTP verso `auth_profile.php` (in particolare con `action=update_data`), `graph_view.php` (`action=preview`) e `graph_realtime.php` (`action=init`), verificando parametri anomali o non numerici associati a impostazioni numeriche del profilo e tentativi di injection nelle query.
* **Database Cacti (`settings_user` e `poller_item`):** Ispezionare la tabella `settings_user` per valori non numerici o sintassi SQL sospette su campi numerici quali `preview_graphs_per_page`, `treeview_graphs_per_page`, `realtime_interval`, `min_tree_width`, `max_tree_width` e `page_refresh`. Controllare i record in `poller_item` per individuare modifiche inattese nel campo `arg1`.
* **Processi e filesystem Linux:** Monitorare processi figli generati dall'utente di servizio del web server o del poller (`www-data`, `apache` o altro account dedicato) tramite shell o comandi insoliti avviati durante la generazione di grafici in tempo reale, nonché nuovi file o script creati nelle directory accessibili dal servizio Cacti.