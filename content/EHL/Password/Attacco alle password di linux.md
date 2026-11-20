---
title: Attacco alle password di linux
description: Tramite OpenSSL, viene generato un hash SHA-512 (con salt) della password "chill".
tags:
  - cybersecurity
  - hacking
  - laboratorio
---
Tramite **OpenSSL**, viene generato un hash SHA-512 (con salt) della password "chill". Successivamente, utilizzando **Hashcat** in modalità dizionario (`-a 0`) e specificando il tipo di hash (`-m 1800`), la stringa viene decifrata in pochissimi secondi sfruttando la corrispondenza nel dizionario `rockyou.txt`.

![[attacco-alle-password-di-linux.png|Attacco alle password di linux]]
