## Mission 0
<img width="1091" height="503" alt="image" src="https://github.com/user-attachments/assets/5b32aada-ff95-4202-9b8a-2d18121e3052" />
voici ce que je trouve quand je fais nmap -sV -p 61616,8161 172.23.0.10  

```

[*] exec: nmap -sV -p 61616,8161 172.23.0.10



Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-02 14:23 +0000

Nmap scan report for tp6-activemq.tp6_dmz_net (172.23.0.10)

Host is up (0.00012s latency).



PORT STATE SERVICE VERSION

8161/tcp open http Jetty

61616/tcp open apachemq ActiveMQ OpenWire transport 5.17.3

MAC Address: DA:D8:39:F4:BE:42 (Unknown)



Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .

Nmap done: 1 IP address (1 host up) scanned in 11.75 seconds
```

## Mission 1

<img width="1063" height="302" alt="image" src="https://github.com/user-attachments/assets/ea89c436-277b-4cf5-98a5-516ea3b6ea36" />  

<img width="675" height="341" alt="image" src="https://github.com/user-attachments/assets/f57e846b-a486-45cd-bfaa-fd27d8981207" />  

## Mission 2

<img width="437" height="181" alt="image" src="https://github.com/user-attachments/assets/0f063b78-bd2b-4d56-a184-2f73aea554cb" />  


<img width="560" height="168" alt="image" src="https://github.com/user-attachments/assets/28d84327-7170-4847-9f00-db1f317e3a64" />  


<img width="465" height="137" alt="image" src="https://github.com/user-attachments/assets/380110bd-a2e6-4a30-8913-cb6b7299ed7b" />  


## Mission 3


<img width="1082" height="182" alt="Capture d&#39;écran 2026-12-02 160455" src="https://github.com/user-attachments/assets/69190b2b-98db-418c-bf57-e39109bdc56c" />  

ce screen montre qu'on est connecté en tant que jump sur le serveur interne et on voit dans les fichiers qui ont des droits SUID (flag qui veut dire que le fichier s'execute avec les droits de l'auteur root) qu'il y a la commande find (usr/bind/find) qui n'est pas censé en avoir le flag car elle ne fait que lire les fichiers du pc  
<img width="362" height="236" alt="Capture d&#39;écran 2026-12-02 162108" src="https://github.com/user-attachments/assets/ea83082c-811f-4686-95cc-cbdede72ef95" />  

## Mission 4
ici j'ai fait la commande pour executer le fichier find ensuite dans la meme ligne j'ouvrre un nouveau terminal en mode privilégié avec -p et ensuite je quitte le fichier find.  
apres je regarde mon id pour vérifier si je suis bien en root et on peut voir euid=0(root)  
la commande head -n 3 permet d'afficher les 3 premiere lignes du fichier etc/shadow  
<img width="511" height="84" alt="image" src="https://github.com/user-attachments/assets/256fa9a5-dfcd-4ec3-904d-959b7716fc95" />  

on se connecte a 172.24.0.5 avec les identifiants donnés dans le tp puis on execute la requete sql pour recuperer les données sensibles cad le flag  

<img width="479" height="182" alt="image" src="https://github.com/user-attachments/assets/3a8aa140-3a45-4884-b386-9865d56dc63b" />


