## I. Installation d'hyperviseur vmware ESXi
Après une recherche sur google.com; cela a permis d'accéder au site 
- [source](https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7.)
- Inscription sur le site afin de pouvoir télécharger le logiciel. Les étapes pour l'installation sont les suivantes:
- Démarrage de la machine virtuelle VMWare
- Création d'une nouvelle machine virtuelle VMWare ESXi
- Clique droit sur la machine virtuelle, aller dans le menu Setting et désactiver le Virtualize Intel VT-x/EPT or AMD/RVI
- Installer la machine virtuelle VMWare ESXi.
Après l'installation on peut démarrer la VM avec l'adresse IP qui apparait. 


## II. Installation des VMs Centos 7
Les étapes sont les suivantes:
- Télécharger Centos 7 grâce à une recherche google.  
- Retourner sur VMWare ESXi et créer une machine virtuelle la dessus et la nommer Centos.
Afin de pouvoir installer Centos sur la machine virtuelle il faut tout d'abord faire la configuration ci-dessous.(exclusivement pour Windows)
- Aller sur le PowerShell en tant qu'administrateur et lancer la commande bcdedit /set hypervisorlaunchtype off afin de désactiver l'hyperviseur et redémarrer son ordinateur
- Relancer VMWare et activer de nouveau Virtualize Intel VT-x/EPT or AMD/RVI 
- Exécuter VMWare ESXi et lancer l'installation de Centos 7 sur cette dernière.

## III. Configuration du vswitch dans l'hyperviseur afin d’avoir pour avoir 2 ports group

### Création du VSwitch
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
### Apres le relancement du "service network" , tapez la commande :
```
nmtui
``` 
pour entrer dans le BIOS de la machine virtuelle (toujours en mode root avec ``` sudo su ```)!

Modifier la connection:
![image](https://user-images.githubusercontent.com/71372488/195106165-79fc358b-96a3-4bbe-919e-aedcdb4379e7.png)

Prendre l'option:
```ens192```
![image](https://user-images.githubusercontent.com/71372488/195106481-3c10cd5d-ffae-40ee-80d9-0f3d1f0d4bc3.png)

Cochez la "connexion automatique" et "disponible à tout les utilisateurs"
![image](https://user-images.githubusercontent.com/71372488/195107107-075d935b-6b2d-4a59-a5fe-4c97cb8068c8.png)

Apres tapez la commande:
``` reboot ```
Pour tout les changements faits.
## Bibliographie:
1. https://moodle.ephec.be/course/view.php?id=13900
2. https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7
3. http://isoredirect.centos.org/centos/7/isos/x86_64/
