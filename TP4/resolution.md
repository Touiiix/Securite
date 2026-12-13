## Mission 1 — Se connecter en administrateur sans mot de passe (SQL Injection)

<img width="641" height="572" alt="Capture d&#39;écran 2026-11-18 143600" src="https://github.com/user-attachments/assets/632288d8-53ee-42b3-9f89-ed72f961da71" />

Activation de l'interception dans Burp Suite (`Proxy > Intercept`) pour capturer la requête HTTP `POST /rest/user/login` envoyée lors d'une tentative de connexion.

<img width="935" height="648" alt="Capture d&#39;écran 2026-11-18 145717" src="https://github.com/user-attachments/assets/3f4958a8-6a75-4f03-81b2-08738b615186" />

Observation de la requête normale : l'application envoie les identifiants au format JSON (`"email":"test"` et `"password":"alade"`), qui seront ensuite insérés par le serveur dans sa requête SQL.

<img width="817" height="584" alt="Capture d&#39;écran 2026-11-18 145930" src="https://github.com/user-attachments/assets/7ddcd3b4-ba0d-4f76-bd4a-1089c6e0b382" />

Modification du champ `email` en `' OR 1=1 --` avant de relâcher la requête (`Forward`). L'apostrophe ferme la chaîne de caractères SQL, `OR 1=1` rend la condition toujours vraie (ce qui sélectionne le premier compte de la table, l'administrateur) et `--` commente la vérification du mot de passe.

<img width="823" height="599" alt="Capture d&#39;écran 2026-11-18 145957" src="https://github.com/user-attachments/assets/508ebb63-e2ec-4060-b587-2546f260a049" />

Le serveur valide l'authentification malgré le faux mot de passe et attribue un jeton de session JWT (`Authorization: Bearer ...`), visible dans les requêtes suivantes (`/rest/user/whoami`).

<img width="743" height="494" alt="Capture d&#39;écran 2026-11-18 150227" src="https://github.com/user-attachments/assets/4a7d164d-c791-49e5-b8f4-aceca5d1f642" />

Confirmation sur la page `/profile` : je suis bien connecté au compte `admin@juice-sh.op` (rôle `admin`) sans connaître son mot de passe.  
**Défense :** Utiliser des requêtes paramétrées pour que la saisie reste traitée comme une donnée et jamais comme une instruction SQL, et limiter les droits du compte de base de données.

---

## Mission 2 — Repérage du point d'entrée de la recherche (SQL Injection)

<img width="1091" height="674" alt="Capture d&#39;écran 2026-11-18 155444" src="https://github.com/user-attachments/assets/fe58fdfe-8fcb-45ff-8913-6b6011296112" />

Dans l'historique HTTP de Burp Suite (`Proxy > HTTP history`), repérage de la requête `GET /rest/products/search?q=` : c'est le paramètre `q` qui transmet ma saisie au serveur et constitue le point d'entrée pour la requête SQL.  

---

## Mission 3 — Exécution de code dans le navigateur (DOM XSS & XSS stockée)

<img width="1075" height="595" alt="Capture d&#39;écran 2026-11-18 163829" src="https://github.com/user-attachments/assets/69bb4ab5-b74a-4e8e-937d-7acef995b6f5" />

**DOM XSS :** En saisissant `<iframe src="javascript:alert(\`xss\`)"> dans la barre de recherche (`/search?q=...`), la donnée est réinjectée sans encodage dans la page et exécutée directement par mon propre navigateur (apparition de la fenêtre d'alerte `xss`).

<img width="959" height="659" alt="Capture d&#39;écran 2026-11-18 165407" src="https://github.com/user-attachments/assets/b1da3790-9875-4de2-881f-3a99e0542943" />

**XSS stockée (tentative d'inscription) :** Interception de la requête `POST /api/Users/` lors de la création d'un compte. L'utilisation de guillemets doubles dans `src="javascript:alert(xss)"` provoque une erreur car elle casse la structure de la requête.

<img width="365" height="28" alt="Capture d&#39;écran 2026-11-18 165128" src="https://github.com/user-attachments/assets/568b339d-b6f7-43d8-930a-49f19031defd" />

Correction du payload en remplaçant les guillemets doubles par des guillemets simples (`"email":"bob<iframe src='javascript:alert(xss)'>@bob.bob"`) pour que le JSON reste valide et que le serveur enregistre l'adresse en base de données.

<img width="436" height="330" alt="Capture d&#39;écran 2026-11-18 170922" src="https://github.com/user-attachments/assets/4f304516-080e-486e-8a23-acff1c0dbbb3" />

Une fois connecté en administrateur sur `/#/administration`, la liste des utilisateurs inscrits (`Registered Users`) affiche le compte `bob` accompagné d'un cadre `<iframe>` : le code stocké sur le serveur s'exécute désormais dans le navigateur de l'administrateur.

<img width="854" height="108" alt="Capture d&#39;écran 2026-11-18 171137" src="https://github.com/user-attachments/assets/9ead3e14-325a-4d92-9f7d-b20ea083fc01" />

L'inspecteur HTML confirme que la balise `<iframe src="javascript:alert(xss)">` a été interprétée comme du code HTML actif dans le DOM de la page d'administration au lieu d'être affichée comme du texte.

<img width="614" height="633" alt="Capture d&#39;écran 2026-11-18 171916" src="https://github.com/user-attachments/assets/6ab690f6-6c22-4575-86ef-22fff3cb7198" />

Ici j'ai refait une injection xss avec un son en .mp3 qu'on peut jouer.
**Défense :** Encoder systématiquement les données en sortie selon leur contexte (HTML, attribut, JavaScript) pour neutraliser les balises, protéger les cookies de session avec `HttpOnly`.
