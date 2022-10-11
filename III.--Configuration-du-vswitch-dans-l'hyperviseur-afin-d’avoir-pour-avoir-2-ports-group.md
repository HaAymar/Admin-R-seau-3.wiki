## Création du VSwitch
- Il faudra créer VSwitch pour 2 groups port:

  - Cliquer sur "Mise en réseau" puis sur "ajouter un commutateur virtuel standard"
![image](https://user-images.githubusercontent.com/71372488/195083936-01c35f9f-987e-407b-84a4-0136138e4ef4.png)

- Création de groupe port:

  - Cliquer sur "Mise en réseau" puis sur "ajouter un commutateur virtuel standard"
![image](https://user-images.githubusercontent.com/71372488/195090859-be17acb1-d21f-43fa-88fe-a7ec10fa0552.png)

  - Choisir le nom du port (ex: Serveur Web)
  - Ajoutez le dans Vswitch crée
  - Activation de la machine virtuelle qui va servir comme un routeur 

- Ajouter 2 adaptateurs dans la machine Virtuelle qui sert comme un routeur  
  
  - Cliquez sur "ajouter adaptateur" reliez un avec 'client' et l'autre avec "server" 
![image](https://user-images.githubusercontent.com/71372488/195096610-86d02c50-5535-4c5c-8272-497a152383c7.png)


- Toujours sur la machine virtuel (routeur) il faudra ajouter dans le fichier "/etc/sysctl.conf"
  - Les étapes se trouvent si dessous
1 . Se connecter en mode root:
```
sudo su
```
2. Installation de Nano:
```
yum install nano
```
3. Ouvrir le fichier:
```
nano /etc/sysctl.conf
```
4. Ajouter la ligne de command dans ce fichier:

```
net.ipv4.ip_forward = 1
```
5. Vérification de la configuration:

```
sysctl -p /etc/sysctl.conf
```
6. Redémarrage du service network:

```
service network restart
```

