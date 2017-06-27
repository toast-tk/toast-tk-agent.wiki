<a href="http://toast-tk.io"><img src="https://github.com/toast-tk/toast-tk-webapp/blob/master/public/images/ToastLogo.png?raw=true" align="left" height="50"></a>
**Toast-tk-agent** is the leightweight desktop application of Toast-Tk framework that records and replays user interactions with the application.

# Documentation

## I.	Presentation :
Toast TK is a tool allowing to treat the data and interact with every application interface. 

<a><img src="https://user-images.githubusercontent.com/20339110/27422411-5a3309aa-572e-11e7-84ee-d583472c16e4.png?raw=true" align="center"></a>

Toast agent is the central interface between the WebApp, the engine and plugins.
 
## II.	INSTALLATION
The agent installation is easy and is done in two steps. 

### A.	System requirements :
The agent automatic installation can be done on Windows 32 or 64 bits. Two installers are available for these two configurations.
It is also possible to install the agent on other computers (Mac or Linux) with manual manipulations. 

### B.	Agent installation :
The agent installation is done through the execution of a msi file. You have simply to follow the steps of the installation and the agent is installed. 

<a><img src="https://user-images.githubusercontent.com/20339110/27422669-625cd54c-572f-11e7-83dc-9fda279c650c.png?raw=true" align="center"></a>

The installation create automaticly file on the repertory choosed at the 3rd step and on the "Toast Repertory". The "Toast Repertory" is :
 `C:\Users\USERNAME\.toast\`

Took note : it is not possible to install the agent on the repertory "Program Files" because the installation has to be done with administrations rights. 

### B.	Plugins installation :

The plugins has to be compiled like the toast-tk-plugin-example (https://github.com/toast-tk/toast-tk-plugin-example).

The jar plugins has to be copied on the agent plugin directory : 
 `C:\Users\USERNAME\.toast\plugins\`

## III.	Utilisation du module execution des scenarii
### A.	La réalisation des cahiers de tests :
Les cahiers de tests sont découpés en scénarios. Un scénario se découpe en plusieurs actions. 
L’enchainement des différentes actions est modulable et permet de réaliser tout type de tests sur tout type d’environnement. 
 
<a><img src="https://user-images.githubusercontent.com/20339110/27422452-7efe5e06-572e-11e7-8ac2-8d6f8ded1162.png?raw=true" align="center"></a>
Figure – Schématisation de l'utilisation de TOAST

Les scénarios se basent sur :
* des modules génériques qui ont été développé pour différent projet et permet de mutualiser les développements
* des modules spécifique qui ont été développé pour ce projet et permet de s’interfacer avec l’application spécifique

La réalisation des cahiers de tests se fait sur des fichiers textes ou via la WebApp au format de phrases simples.
Voici un exemple simple de scénarios faisant un appel POST : 

> || scenario || service ||
> 
> | Scenario {{ID}} |
> 
> | Definir le timeout : *5000* ms |
> 
> | Se connecter au WebService Nom: *$NomSchema* Login: *$wsUser* Pswd: *$wsPassword* |
> 
> | Se connecter au serveur URL: *$URLWS* Port: *$PortWS* |
> 
> | Definir le header *Content-type* a *application/xml* |
> 
> | Appeler le service POST *$URLPUT* avec les donnees *$post* |
> 
> | Recuperer le dernier message erreur |
> 
> | Recuperer le dernier status code |
> 


La lecture des phrases se fait de façons génériques :
* la phrase et la donnée de sortie associée sont séparé par des pipes « | »
* les variables ont comme entête par des « $ ».
* les données en entrée sont encadrées par des « * »  
La liste des phrases disponible sur l’excel fournis avec l’installeur et sont trié par nom de plugin. 

### B.	La configuration :
L’exécution est simple et génère un rapport html. 
Pour lancer l’application, il suffit d’exécuter le raccourci positionné sur le bureau ou l’exécutable dans le répertoire de l’application. 

Ce répertoire est par défaut :
`C:\Users\USERNAME\ToastTK\Toast-Agent.exe`

Lorsque l’application se lance, l’agent se trouve en bas à droite de votre écran comme le montre l’impression écran de droite. 

L’application a plusieurs fonctionnalités. La fonctionnalité qui nous intéresse est l’exécution des scripts (Execute Scripts).

Pour ce faire, il est nécessaire de configurer l’application avant d’exécuter les scripts via Settings. Pour exécuter les scripts, seul les 2 paramètres de droite du premier onglet nous intéresse : 
* Plugin directory est le répertoire où se situe les plugins : par défaut correctement configuré.
* Script Directory est le répertoire où se situe les scripts : tous les scripts dans ce répertoire seront exécuté à la suite. 


Pour le module web-driver, il est possible de modifier le paramétrage par défaut du fichier toast.properties qui se trouve dans le répertoire par défaut (C:\Users\USERNAME\ToastTK\ toast.properties).

### C.	L’exécution:

Une fois le paramétrage réalisé, il suffit de lancer les scripts via le menu principal. L’exécution du script génère un fichier HTML que vous pourrez retrouver sur le répertoire :
`C:\Users\USERNAME\.toast\target\toast-test-results\`

<a><img src="https://user-images.githubusercontent.com/20339110/27422732-8eb1e6b4-572f-11e7-86f7-64de9f2e834c.png" align="center"></a>


