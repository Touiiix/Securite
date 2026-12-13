## Exercice 1 
# ARP cache poisoning

Ici on envoi une fausse requête ARP `(op=1)` depuis MAC_M `(10.9.0.105)` vers MAC_A `(10.9.0.5)` en usurpant l'IP de MAC_B `(10.9.0.6)`  
La table ARP de `MAC_A` a été modifiée et associe désormais l'IP de `MAC_B` à l'adresse `MAC_M`.
ARP ne vérifie pas l'authenticité de l'émetteur, la victime met à jour son cache en faisant confiance aux paquets reçus.
<img width="1082" height="119" alt="image" src="https://github.com/user-attachments/assets/e963745b-8a66-461a-8b71-44490d98fd6b" />  

# Man-In-The-Middle (MITM)

Ici on active le routage IP `(ip_forward=1)` sur MAC_M, ensuite on exécute un script Scapy empoisonnant en continu les caches ARP de MAC_A et MAC_B, et on capture le trafic sur le port 23 via `tcpdump`.  
La connexion Telnet entre A et B fonctionne normalement sans que la victime ne s'en rende compte, et la capture réseau révèle l'identifiant `(seed)` et le mot de passe `(dees)` en clair.  
En position man-in-the-middle (MITM), un attaquant intercepte tout le trafic qui n'est pas chiffré, l'utilisation de SSH à la place de Telnet aurait chiffré les échanges et empêché la lecture des identifiants.  
<img width="521" height="174" alt="image" src="https://github.com/user-attachments/assets/9584c217-d3cc-4e02-bd29-c6791e1dc57e" />  

<img width="707" height="331" alt="image" src="https://github.com/user-attachments/assets/8bec8c6a-d214-444a-becc-09b1aa83b38a" />  

## Exercice 2 · DNS cache poisoning
le script Scapy (dns_sniff_spoof.py) a détourné la résolution de www.example.net vers 10.0.2.5 avec un TTL de 259 200 s
<img width="574" height="122" alt="image" src="https://github.com/user-attachments/assets/a4d206b7-e0dd-4c93-bd77-0cbebab0bf3e" />

## Exercice 3  Rendre un service indisponible (SYN flood)

J'ai essayé de faire l'exo 3 mais ca ne marche pas je ne comprend pas pourquoi
<img width="523" height="413" alt="image" src="https://github.com/user-attachments/assets/f3ea525e-3e94-41ad-934c-397a987c6f0f" />
