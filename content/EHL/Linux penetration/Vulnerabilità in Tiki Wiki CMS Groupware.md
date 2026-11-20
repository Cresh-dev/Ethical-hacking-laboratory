---
title: Vulnerabilità in Tiki Wiki CMS Groupware
description: Questo scenario affronta le vulnerabilità del software Tiki Wiki CMS Groupware (versione 1.9.5), identificato dal report VA come un prodotto giunto alla fine…
tags:
  - cybersecurity
  - hacking
  - laboratorio
---
==Questo scenario affronta le vulnerabilità del software Tiki Wiki CMS Groupware (versione 1.9.5), identificato dal report [[Vulnerability Assessment|VA]] come un prodotto giunto alla fine del suo ciclo di vita (End of Life) e quindi privo di aggiornamenti di sicurezza==. 

![[vulnerabilita-in-tiki-wiki-cms-groupware.png|Vulnerabilità in Tiki Wiki CMS Groupware]]

Vengono analizzati due exploit specifici. 
## CVE-2006-5702

![[vulnerabilita-in-tiki-wiki-cms-groupware-cve-2006-5702.png|Vulnerabilità in Tiki Wiki CMS Groupware — CVE-2006-5702]]

Il primo, identificato dalla CVE-2006-5702, è una _Information Disclosure_ che permette a un utente non autenticato di estrarre le credenziali del database MySQL causando un errore mirato tramite la variabile `sort_mode`.

![[vulnerabilita-in-tiki-wiki-cms-groupware-cve-2006-5702-2.png|Vulnerabilità in Tiki Wiki CMS Groupware — CVE-2006-5702 (2)]]

## CVE-2007-5423

![[vulnerabilita-in-tiki-wiki-cms-groupware-cve-2007-5423.png|Vulnerabilità in Tiki Wiki CMS Groupware — CVE-2007-5423]]

Il secondo attacco (CVE-2007-5423) è una grave vulnerabilità di _Remote PHP Code Execution_ causata dalla mancata sanitizzazione degli input dell'utente nello script `tiki-graph_formula.php`. 

![[vulnerabilita-in-tiki-wiki-cms-groupware-cve-2007-5423-2.png|Vulnerabilità in Tiki Wiki CMS Groupware — CVE-2007-5423 (2)]]

Quest'ultimo viene sfruttato utilizzando uno specifico modulo di [[Exploitation con Metasploit|Metasploit]] 5 (eseguito in un container Docker per questioni di compatibilità) che garantisce all'attaccante l'apertura di molteplici sessioni di command shell.