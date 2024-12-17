## Identification du problème
***

Je lance le serveur `dhcp` ( `commande dhcpd` ), les serveurs `resolver `et `soa `( `commande named` ) et le serveur `web` (`commande apache2ctl start`) .

Après quelques manipulations, je me rends compte que il y a un problème avec `links vers http://www.woodytoys.lab` qui donne une `erreur 404`. Je dois trouver la source de ce problème.

## Collecte des symptômes
***
### **Commande `ping www.google.com` et `dig www.google.com` :** 
![image](https://github.com/user-attachments/assets/b5d1d4ec-0869-4a95-9b92-c451716ed56a)
![image](https://github.com/user-attachments/assets/05fc66c5-8dd8-44c3-9a71-0507b67bff75)

### **Commande `ping www.woodytoys.lab` et `dig www.woodytoys.lab` :**
![image](https://github.com/user-attachments/assets/047b4567-4f69-4122-bfe9-12f8a97a6606)

### **Commande `links www.woodytoys.lab`  et `links blog.woodytoys.lab` :**

blog:
![image](https://github.com/user-attachments/assets/911c6d86-b7c3-4dc0-9fc8-6465e573319c)

www:
![image](https://github.com/user-attachments/assets/d7cff858-dec8-46eb-b422-4f1d323848f2)

Il y a un problème avec `links vers http://www.woodytoys.lab` qui donne une `erreur 404`.

Capture Wireshark entre le `switch` et le serveur `www `.

![image](https://github.com/user-attachments/assets/193fe7df-e508-41d4-bada-39d5303e822b)

1.Établissement de la connexion TCP (Handshake en 3 étapes) :
   - L'hôte 192.168.0.10 envoie un SYN vers 192.168.0.4 pour démarrer une connexion sur le port 80 (HTTP).
   - L'hôte 192.168.0.4 répond avec un SYN-ACK.
   - 192.168.0.10 envoie un ACK pour compléter le handshake.

2.Requête HTTP :

   - L'hôte 192.168.0.10 envoie une requête GET / HTTP/1.1 pour demander une ressource au serveur.

3.Réponse du serveur HTTP :

   - Le serveur 192.168.0.4 répond avec un 404 Not Found pour indiquer que la ressource demandée n'existe pas.

4.Fermeture de la connexion TCP (FIN/ACK) :

   - Une fermeture gracieuse de la connexion TCP est initiée.
   - 192.168.0.4 envoie un segment FIN, ACK pour signifier la fin de la connexion.
   - 192.168.0.10 confirme par un ACK.

Le site `www.woodytoys.lab` renvoyait une erreur `"404 Not Found"`, tandis que `blog.woodytoys.lab` fonctionnait correctement. Wireshark montrait la même chose : des requêtes HTTP sans réponse valide pour `www.woodytoys.lab` et une réponse correcte pour `blog.woodytoys.lab`. J'en deduis donc déduit que le problème ne peux venir que de la configuration du fichier `www.woodytoys.lab.conf`.

### **Lecture de fichier :**
![image](https://github.com/user-attachments/assets/adc79190-dd91-441a-ab48-018cc1730a7e)

J'ai constaté que la ligne `DirectoryIndex` était configurée pour pointer vers `home.html` au lieu de `index.html`, ce qui expliquait pourquoi le serveur cherchait un fichier inexistant d'où le `404 Not Found`.

## Description du problème
***
Le problème provient d'une configuration incorrecte dans le `VirtualHost` pour le domaine `www.woodytoys.lab` :
- Le `VirtualHost` pour `www.woodytoys.lab` est configuré avec un paramètre `DirectoryIndex` pointant vers `home.html` au lieu de `index.html`. Cela signifie qu'`Apache` cherchera uniquement un fichier `home.html` pour servir comme page d'accueil et renverra une `erreur 404` si `home.html` est absent.
- Absence du fichier `home.html` dans le répertoire du site web, cela empêche `Apache` de répondre correctement aux requêtes HTTP vers la racine du site. Ce qui entraine une `erreur 404 Not Found` lorsque j'accède au `www.woodytoys.lab` .



## Proposition de solution
***

Il faut modifier le `DirectoryIndex`, dans le `Virtualhost `du blog, pour que celui pointe vers `index.html` au lieu de `home.html`.

## Vérification de la solution
***
Le site est bien affiché !

![image](https://github.com/user-attachments/assets/b221e647-1d8b-40e1-9d8a-98cb8b9107c0)


