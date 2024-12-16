# Identification du problème
***
Le site `blog.woodytoys.lab` affiche par inadvertance le contenu destiné au site principal `www.woodytoys.lab`.

# Collecte des symptômes
***
### **Vérification de la commande `ping blog.woodytoys.lab` :**

![image](https://github.com/user-attachments/assets/e9368fe1-00c7-46fe-97bc-7c11c04673c4)
![image](https://github.com/user-attachments/assets/35e934f1-5f6e-4eb9-ba09-02af045fad9e)

### **Vérification de la commande `ping www.woodytoys.lab` :**

![image](https://github.com/user-attachments/assets/fc938b2f-d7eb-4f6e-a7ee-9d55349c7d80)
![image](https://github.com/user-attachments/assets/0e231eff-8eb4-47e1-bd74-59f6520e1f55)

- Les commandes `ping blog.woodytoys.lab` et `ping www.woodytoys.lab` montrent que les deux domaines se résolvent en `192.168.0.4`.
Les paquets ICMP sont échangés avec succès (latence basse, sans pertes).

- Les trames ICMP et DNS montrent un comportement normal, confirmant l'absence de problème de connectivité ou de résolution.

***


### **Exécution de la commande `dig blog.woodytoys.lab` :**

![image](https://github.com/user-attachments/assets/54a2e43e-ee34-4c38-84f1-6ca7034cf9f4)

### **Exécution de la commande `dig www.woodytoys.lab` :**

![image](https://github.com/user-attachments/assets/354b7c72-dd14-4563-b2e2-9ebbfc6577cd)

- Le retour de ces commandes montrent que les deux noms de domaine aboutissent à la même adresse **`IP 192.168.0.4`**, expliquant pourquoi `blog.woodytoys.lab` affiche le contenu de `www.woodytoys.lab`. 
- `blog.woodytoys.lab` est défini comme un `CNAME `pointant vers `www.woodytoys.lab`.


***
### **Links vers `blog.woodytoys.lab` et le `www.woodytoys.lab` :**

![image](https://github.com/user-attachments/assets/94c7a1c2-18c0-4b8e-bb9a-c60bb926f783)
![image](https://github.com/user-attachments/assets/223f4f55-8ac9-4932-91b4-b22b544f1b5f)

Je remarque qu’il y a un souci ici : les liens vers `http://blog.woodytoys.lab` et `http://www.woodytoys.lab` redirigent tous deux vers la même page, celle de `www`.


***
### **Exécution de la commande `apache2ctl -S` :**

![image](https://github.com/user-attachments/assets/292d9065-bc4e-447d-be40-ed5665e9ca86)


Je remarque que blog est configuré sur le `port 8000`, j'essaie de `links http://blog.woodytoys.lab:8000`, ce qui m'amène sur la page du blog !


# Description du problème
***

Mauvaise configuration dans apache :

- Le DNS résout correctement `blog.woodytoys.lab` et `www.woodytoys.lab`, mais le serveur web ne traite pas correctement les requêtes en raison de la configuration des ports.

- Le `VirtualHost` pour `blog.woodytoys.lab` est configuré sur le `port 8000` au lieu du `port 80`, comme la plus part des rêquetes arrivaient sur le `port 80`, elles étaient traitées par le `Virtual Host` principal` www.woodytoys.lab`, entrainant une redirection incorrecte.

# Proposition de solution
***

Il faut modifier le port dans le `VirtualHost `du blog. `8000 ` par : `80`.
   

# Vérification de la solution

`commande : links http://blog.woodytoys.lab`

![image](https://github.com/user-attachments/assets/549a9e2b-905b-4cac-a2eb-407087d0c261)

