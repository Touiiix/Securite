# TP1 — Fiche de renseignement ACME-BE (nom, prénom)
## Trouvailles
| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | wifi invités SSID : ACME-Guest mdp : ACME{zoom_sur_le_post_it} | http://localhost:8080/files/equipe-2024.jpg  | recherche dans la mediatheque  | non  |
| 2 | oubli de retirer l'autoindex | http://localhost:8080/files/notes.txt | recherche dans la médiatheque | non |
| 3 | siege se trouve a louvain la neuve dans la rue Pass. de l'Ergot | metadonnées de l'image siege.jpg | grace a exiftool on peut avoir les métadonnées qui nous donne la longitude et latitude il suffit de l'entrer dans google maps | non |
| 4 | le rapport 2025 a été fait par j.Lefevre avec Microsoft Word 2019 le 14 octobre 2026 | Rapport_2025.pdf | grace a exiftool on peut connaitre la personne qui a créé et modifié le fichier, on peut connaitre l'outil utilisé et la date de création/modification | non |

## Flags
| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | ACME{zoom_sur_le_post_it}  | http://localhost:8080/files/equipe-2024.jpg | dans la médiatheque en cliquant sur une image | 
| 2 | ACME{docx_chemin_interne} | procedure-vpn.docx | dans la médiatheque et je le converti en .txt pour le lire |
| 3 | ACME{html_source_oublie} | code de la page d'accueil | F12 pour accéder a l'outil d'inspection ou bien clic droit -> inspecter |
| 4 | ACME{pdf_metadata_auteur} | metadonées du rapport-2025.pdf | exiftool |
| 5 | ACME{exif_garde_tout} | métadonnées de l'image siege.jpg | exiftool |

## mission 4
dans le whois on peut voir l'entreprise qui gere le nom de domaine ici BELNET  
<img width="410" height="193" alt="image" src="https://github.com/user-attachments/assets/f37d1526-4070-4e7f-9a2a-78d52d0970b5" />  
avec le MX on peut qui héberge les mail de l'entreprise ici on voit que c'est outlook  
<img width="241" height="29" alt="image" src="https://github.com/user-attachments/assets/f2c86b45-e0fd-4594-883b-95a7de493e68" />  
grace au dig TXT on peut savoir qu'ils utilisent anthropic ou bien adobe  
<img width="579" height="115" alt="image" src="https://github.com/user-attachments/assets/d0fefdc7-acb1-4f01-a00e-d7aad2651deb" />  


Toutes ces informations permettent a une personne malveillante de faire une arnaque sur mesure pour piéger plus facilement quelqu'un de l'entreprise

## Le profil de la cible

| Question du fraudeur | Votre réponse | Source |
|---|---|---|
| Qui dois-je convaincre de faire un virement ? |  |  |
| Au nom de qui vais-je écrire ? | Jean Lefevre qui est le CEO | Page équipe  |
| Quelle adresse e-mail vais-je imiter | j.lefevre@acme-be.be`] | Format des adresses e-mail publiées sur le site |
| Quand frapper ? |  |  |
| Quels détails internes rendront mon message crédible ? (au moins 2) | 1. Préparation du `Rapport_2025.pdf` par `j.Lefevre` avec Microsoft Word 2019. | 1. Métadonnées de `Rapport_2025.pdf` (`exiftool`) |
| Par quel portail l'employé se connecte-t-il ? |  |  |

## Le kit du fraudeur
(qui viser, au nom de qui, quelle adresse, quand, quels détails, quel portail — chaque
ligne sourcée)
## Le phishing kit (mission 6)
(ce qui trahissait le faux portail ; pourquoi le MFA et le gestionnaire de mots de
passe protègent)
## Recommandations pour ACME (3, dont une anti-phishing)
## Une action pour moi
