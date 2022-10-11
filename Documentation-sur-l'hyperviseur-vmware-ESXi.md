## I. Installation d'hyperviseur vmware ESXi
Après une recherche sur google.com; cela a permis d'accéder au site https://customerconnect.vmware.com/en/evalcenter?p=free-esxi7.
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

### 2. Serveur Web