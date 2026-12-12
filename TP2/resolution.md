# TP2 — Fiche de surface d'attaque d'ACME

Nom / identifiant : Léo Lelievre HE202480
Date : 12/12/2026
Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée  
<img width="388" height="369" alt="image" src="https://github.com/user-attachments/assets/715cbb2f-c5b6-4d2c-b0b8-15930bae2e5f" />  

<img width="569" height="326" alt="Capture d&#39;écran 2026-12-12 131239" src="https://github.com/user-attachments/assets/f0458637-d2da-4d8b-ae2f-4943d7480e48" />  

<img width="566" height="378" alt="Capture d&#39;écran 2026-12-12 130906" src="https://github.com/user-attachments/assets/3efa56f5-1b32-4650-9aa6-dff1c638ce61" />  


| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| 172.21.0.10 | 80 tcp | Apache httpd 2.4.69  | le scan fait les 1000 ports les plus courants |
| 172.21.0.11 | 22 tcp | Open ssh 8.9p1 | le scan fait les 1000 ports les plus courants |
| 172.21.0.13 | 6379 tcp | Redis key-value store 7.4.11 | trouvé grace au scan ciblé sur 6379 |
| 172.21.0.14 | aucun port ouvert | pas d'info | le scan fait les 1000 ports les plus courants |
| 172.22.0.12 | 3306 tcp | mysql 8.0.43 | le scan fait les 1000 ports les plus courants |
| 172.22.0.13 | 139 et 445 tcp | netbios-ssn samba smbd 4 | le scan fait les 1000 ports les plus courants |
| 172.22.0.14 | 161 udp | SNMPv1 server; SNMP Laboratories (formerly 'pysnmp') SNMPv3 server (public) | trouvé grace au scan udp ciblé |

Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.  

Ici on peut trouver la version : Redis key-value store 7.4.11 (64 bits)  
Et on peut aussi voir que redis a le role master  
<img width="416" height="278" alt="image" src="https://github.com/user-attachments/assets/45695c55-cd39-43d5-b52c-fd07f7bedf52" />


## Constat 1

<img width="595" height="274" alt="image" src="https://github.com/user-attachments/assets/5bb53638-ebe7-493d-a467-26e37c92a276" />  
<img width="463" height="547" alt="image" src="https://github.com/user-attachments/assets/f04e43e5-1766-4cf1-a7e7-1ca835db4d67" />  

- Observation et preuve (commande, fichier de sortie ou paquet) : Quand on accede à`//172.22.0.13/staff` avec (`smbclient //172.22.0.13/staff -U 'jdoe%Summer2024!'`) nous montre que dans `staff_roster.txt` Un message nous dit qu'il ya des infos sensibles dans la DB. La requête SQL `select * from system_config;` sur la base `employees` confirme la présence en clair des identifiants `backup_user` = `adminservice` et `backup_pw` = `BaK-2024-c0ld!`.
- Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) : Accès via des comptes fournis pour le TP (`jdoe` pour smbclient et `root` sur MySQL).
- Risque / information réellement accessible : Un utilisateur interne ou un attaquant qui a un accès légitime à la base récupère le mot de passe d'un compte technique de sauvegarde (`adminservice`), cela permet d'utiliser d'autres services.
- Ce que la preuve ne démontre pas : Elle ne prouve pas qu'un attaquant anonyme (invité) peut lire ces secrets sans authentification préalable, ni que le compte `adminservice` est actif sur un autre serveur.
- Protection proposée et vérification attendue (y compris l'usage légitime) : Supprimer le mot de passe en clair de `system_config`, restreindre les droits SQL selon le moindre privilège, et vérifier qu'un compte standard ne peut plus lire `system_config` tout en conservant l'accès aux tables (`employees`, `departments`).

## Constat 2

<img width="1027" height="128" alt="image" src="https://github.com/user-attachments/assets/ed002f58-8f8d-4cac-a713-3018d7a13c44" />  

- Observation et preuve (commande, fichier de sortie ou paquet) : L'en-tête HTTP (`curl -I http://127.0.0.1:8080/`) montre la version `Apache/2.4.49`, `searchsploit` montre que cette version est vulnérable. La requête `curl -s --path-as-is -d 'echo Content-Type: text/plain; echo; head -n 8 /etc/passwd' 'http://127.0.0.1:8080/cgi-bin/.%2e/%2e%2e/%2e%2e/%2e%2e/bin/sh'` permet de lire le fichier système `/etc/passwd` du conteneur.
- Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) : Test de vulnérabilité non authentifié exploitant une faille connue de traversée de répertoires (`Path Traversal` + CGI actif) sur le port HTTP `8080`.
- Risque / information réellement accessible : Un attaquant externe sans identifiant peut lire des fichiers système sensibles (`/etc/passwd`, code source, fichiers de configuration) et exécuter des commandes avec les droits du processus Apache.
- Ce que la preuve ne démontre pas : Elle ne prouve pas un accès direct en `root` sur la machine hôte le test reste limité à l'intérieur du conteneur en lecture seule sur `/etc/passwd`.
- Protection proposée et vérification attendue (y compris l'usage légitime) : Mettre à jour Apache vers une version corrigée et restreindre les droits d'accès aux répertoires. Vérification : la requête malveillante doit renvoyer une erreur `400 Bad Request` ou `403 Forbidden`, tandis que la page légitime `http://127.0.0.1:8080/` reste accessible (`200 OK`).

## Synthèse

- **Priorité 1 — Corriger Apache 2.4.49 (`CVE-2021-41773`) :** La faille est exploitable à distance sans aucun mot de passe et permet de lire des fichiers système voire d'exécuter des commandes. Action : mettre à jour Apache vers une version supérieure.
- **Priorité 2 — Supprimer le secret en clair dans MySQL (`system_config`) :** Le mot de passe du compte de sauvegarde `adminservice` (`BaK-2024-c0ld!`) est exposé en clair en base. Action : déplacer le secret et restreindre les permissions SQL.
- **Priorité 3 — Désactiver SNMPv2c (`public`) :** L'équipement `172.22.0.14` expose sa configuration matérielle avec une community par défaut non chiffrée. Action : migrer vers SNMPv3 avec authentification et chiffrement.

## Traces conservées

- Sorties Nmap : Fichiers `scan-dmz.txt`, `scan-lan.txt` et `scan-redis.txt` enregistrés dans `~/tp2-traces/`.
- PCAP et paquet commenté : Fichier `reseau.pcapng` — le paquet n°1 montre le scan TCP `SYN` de `172.22.0.1` vers `172.22.0.13:445`, et le paquet n°4 (`SNMP get-next-request` vers `172.22.0.14`) expose la community `public` en clair.
- Preuve pour Moodle : capture + commande + une phrase.  
`echo "TP2 - HE202480" && snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1` :  
<img width="1093" height="122" alt="image" src="https://github.com/user-attachments/assets/492d3d10-8cdd-4a13-82a3-da6cfde6b4be" />  
L'interrogation SNMPv2c de l'hôte `172.22.0.14` avec la community par défaut `public` expose en clair les informations système du routeur enum-edge-router-01.

`echo "TP2 - HE202480" && curl -s --path-as-is -d 'echo Content-Type: text/plain; echo; head -n 8 /etc/passwd' 'http://127.0.0.1:8080/cgi-bin/.%2e/%2e%2e/%2e%2e/%2e%2e/bin/sh'`  
L'exploitation en lecture seule de la faille `CVE-2021-41773` sur `Apache/2.4.49` (`127.0.0.1:8080`) permet d'afficher le contenu de `/etc/passwd` sans authentification.  

<img width="1027" height="128" alt="image" src="https://github.com/user-attachments/assets/ed002f58-8f8d-4cac-a713-3018d7a13c44" />  
Voici la trace wireshark qui prouve que le mot de passe est en clair  
<img width="1033" height="584" alt="Capture d&#39;écran 2026-12-12 140931" src="https://github.com/user-attachments/assets/e56cb683-cee0-432d-a4ba-3af3febcf670" />
