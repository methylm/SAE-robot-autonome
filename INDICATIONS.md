## fichier d'indications globales, pour divers librables, l'idées est de recentrer la liste
## des livrables est d'énoncer clairement ce que les documents doivent afficher, representer
## on doit pouvoir indiquer si un livrable est conforme ou non, en se fiant à ce qui est 
## énoncé ici


Pour les diagrammes mermaid, il faut créer un fichier markdown, puis faire ```mermaid et écrire le diagramme et terminer par ```.
Utiliser l'extension mermaid preview et un bouton "edit diagram" apparait juste au dessus du code du diagramme, on peut le
visualiser comme ça, sinon, ctrl-shit-v

pour plantuml
mettre 
"""{
    "plantuml.render": "Local",
    "plantuml.exportFormat": "svg",
    "plantuml.exportOutDir": "docs/exports"
}""" 
dans .vscode/settings.json (le créer si besoin)
puis ctrl-shift-p generate current diagram
pour exporter, plantuml, export current diagram

pour générer les svgs des diagrammes, qui sont tous visibles dans all.md :
chmod +x generate-svgs.sh
./generate-svgs.sh -p ./diagrams -s ./exports
(le script est dans /diagrams)

1&2
— Procès-verbal de réception (inventaire, anomalies, références des composants relevées).
— Schéma fonctionnel (chaînes d’information et d’énergie) et schéma structurel du système.
— Tableau de mesures puissance : (Vbat , I, P ) pour chaque état, signaux PWM, ondulation du bus 5 V, courbe de décharge et estimation d’autonomie commentée.
— Procès-verbal d’essais des fonctions d’origine (tableau conforme / non conforme).
3
Cartographie du code (tableau fonction → rôle → statut garder/supprimer) et plan d’épuration argumenté, validés en revue de fin de séance.
4
Firmware épuré (dépôt Git), journal des tests de non-régression, dossier de vérification initial conforme au modèle fourni.


/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
NON FAIT
/////////////////////////////////////////////////////////////////////////
Séances 1 et 2

- Procès-verbal d’essais des fonctions d’origine.
- Tableau de conformité des fonctions.

- Schéma de la chaîne d’information.
- Schéma de la chaîne d’énergie.
- Schéma structurel du système.
Séance 3
- Cartographie du code source.
- Tableau des fonctions et de leurs rôles.
- Identification des fonctions à conserver ou supprimer.
- Plan d’épuration argumenté.
- Validation en revue de fin de séance.
Séance 4
- Firmware épuré.
- Journal des tests de non-régression.
- Dossier de vérification initial conforme au modèle fourni.

- Dépôt Git du firmware.
/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
A REPRENDRE / A REPRECISER AVANT VALIDATION "FINALE"
/////////////////////////////////////////////////////////////////////////
- Schéma de la chaîne d’information.
- Schéma de la chaîne d’énergie.
- Schéma structurel du système.
- Dépôt Git du firmware.
/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
FAIT / PRET POUR ETRE DANS LE RAPPORT
/////////////////////////////////////////////////////////////////////////
- Procès-verbal de réception.
- Inventaire des composants.
- Relevé des références des composants.
- Relevé des anomalies.
- Tableau des mesures de tension batterie pour chaque état.
- Tableau des mesures de courant pour chaque état.
- Tableau des puissances consommées pour chaque état.
- Relevé des signaux PWM.
- Mesure de l’ondulation du bus 5 V.
- Courbe de décharge de la batterie.
- Estimation commentée de l’autonomie.



/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
DIAGRAMMES

Le diagramme de la chaîne d’acquisition représente la transformation d’une grandeur physique en une donnée exploitable. Il comprend exclusivement les fonctions de captation, de conditionnement, de conversion et d’acquisition des signaux. Les grandeurs mesurées, les composants, la nature des signaux et les interfaces doivent être explicitement identifiés.

Son périmètre commence à la grandeur physique mesurée et s’arrête à la disponibilité de la donnée numérique. Les algorithmes de décision, les lois de commande, les actionneurs et les circuits de puissance sont exclus.

Le diagramme de la chaîne d’information représente la circulation et le traitement des données nécessaires au pilotage du système. Il comprend les fonctions d’interprétation des mesures, de traitement des consignes, de décision, d’asservissement et de génération des ordres de commande.

Son périmètre commence aux données acquises et aux consignes utilisateur, et s’arrête aux ordres transmis à la chaîne d’énergie ainsi qu’aux informations restituées à l’utilisateur. Les mécanismes internes d’acquisition, les conversions énergétiques et les détails d’implémentation logicielle sont exclus. La chaîne d’acquisition est représentée comme un bloc fonctionnel unique, sans être redétaillée.

Le diagramme de la chaîne d’énergie représente l’acheminement et la transformation de l’énergie nécessaire à la réalisation de l’action attendue. Il comprend exclusivement les fonctions d’alimentation, de distribution, de conversion, de transmission et d’action. Les formes d’énergie et les grandeurs physiques associées doivent être identifiées à chaque liaison.

Son périmètre commence à la source d’énergie et s’arrête à l’action physique produite. Les capteurs, les traitements numériques, les algorithmes et les lois de commande sont exclus. Les ordres de commande apparaissent uniquement comme des entrées externes des organes de distribution.
Convention commune
Les trois diagrammes doivent être complémentaires, sans redondance fonctionnelle. Chaque composant est représenté selon la fonction qu’il assure dans la chaîne concernée. Les interfaces entre chaînes sont explicitement identifiées, sans développer le contenu des chaînes adjacentes. La représentation doit rester homogène, concise, lisible et techniquement rigoureuse.

/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////

### SEANCE 1
### SEANCE 2
### SEANCE 3

Principe : la mise à jour d’un programme existant commence par une prise de connaissance
méthodique : on ne modifie jamais ce que l’on n’a pas compris.
Procédure :
— Récupérer le projet officiel du constructeur (annexe C), le compiler et le téléverser pour
vérifier que vous reproduisez le comportement d’usine.
— Cartographier le firmware : pour chaque fonction du code d’origine, indiquer sa contri-
bution au traitement (échantillonnage, filtrage, régulation, sortie PWM) ou aux interfaces
7Département Génie Électrique et Informatique Industrielle
SAÉ 3.2 — Robot Tumbller — Semestre 3
(Bluetooth, infrarouge, bouton, LEDs, capteurs, surveillance de tension). Localiser l’inter-
ruption 5 ms et identifier ce qui doit impérativement y rester.
— Auditer : lister les fonctions inutiles pour la mission (modes à supprimer), les valeurs
numériques non nommées, les duplications, les chemins morts.
— Rédiger le plan d’épuration : ce que l’on garde, ce que l’on supprime, dans quel ordre, et
les tests de non-régression à rejouer après chaque étape.

### SEANCE 4

Principe : épurer ne veut pas dire « faire plus court » mais ne conserver que ce qui sert la
mission, de façon lisible, testable et vérifiable. Le comportement d’équilibre d’origine doit
être strictement conservé.
Procédure :
— Réorganiser le code en modules (par exemple : centrale inertielle, équilibre, moteurs, ultra-
sons, LEDs, communication, supervision), constantes nommées, en-têtes documentés.
— Supprimer par étapes successives les fonctions non retenues, en rejouant à chaque étape
les tests de non-régression : équilibre statique 60 s (EX1), tenue après un choc léger,
redressement par mode rebond d’origine.
— Versionner chaque étape dans Git ; toute régression doit pouvoir être annulée rapidement
et l’incident consigné.
— Constitution du dossier de vérification : pour chaque test, objectif, procédure, matériel,
résultat, conclusion.

/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////
<<<<<<< HEAD

le projet est déjà découpé en diférents fichiers, mais les responsabilités sont mélangées, elles ne sont pas séparées
les fonctions sont difficilement réutilisables et testables unitairement
le code est couplé à des variables globales
le code n'est pas lisible tel quel
absence de documentation

L'objectif de la séance 3 et d'avoir identifié les mécanismes principaux 
du code d'origine, les fonctions et variables principales, l'appel de la fonction
qui va effectuer l'acquisition des données, actualiser le filtre de Kalman, 
et actualiser les consignes de mouvement du robot (elles ne sont pas toutes
effectuées à la même fréquence).
 
Le code d'origine est composé d'un fichier Tumbbler.ino qui est le point d'entrée
du firmware, c'est le fichier à compiler (avec tous les autres fichiers présents 
dans le même dossier racine).

Une partie de la compléxité du code est déportée dans des fichiers séparés.
Ainsi que le code relatif à l'initialisation des capteurs par exemple.
 
L'objectif de la séance 4 était d'avoir un code épuré (donc en ne gardant de l'original
que ce qui est nécessaire au projet, donc pas de bluetooth ou d'infrarouge pour l'instant,
ni de mode d'éclairage, on garde uniquement la base avec l'asservissement par le filtre de Kalman,
puis les modes de mouvements).

On garde dans un dossier, le code d'origine en référence avant quoi que ce soit.
Le code actuel présente plusieurs domaines, parfois recoupés entre eux.
Le code d'origine téléversé sur le robot est fonctionnel, les modes de mouvements d'origine
sont fonctionnels.
 
Dans un premier temps, on regarde l'utilité de chaque fichier, car les responsabilités
sont un minimum déportées bien que pas vraiment séparées initialement. Ca sera 
une tâche à faire lors de la refonte : bien séparer les responsabilités entre 
elles : initialisation des broches/interuptions, machines à état, acquisition
(routine périodique), execution principale, arrêts, calculs complexes, enregistrement
des données, communication I2C/IR/Bluetooth/Wifi.
 
-Tumbller.ino : Initialisation du robot, branchement de l'état du mode 
de fonctionnement et de la logique de mouvement à adopter. A revoir complètement
-BalanceCar.h : Lecture des capteurs et calcul de l'équilibre (5ms soit 200Hz). 
A revoir complètement
-Command.h : lecture des appuis boutons et commandes bluetooth. A revoir également
-mode.h : Définit les enums de modes de mouvement et fonctionnement, à revoir dans
notre cas
-Ultrasonic.h : Mesure de la distance frontale et gestion de l'infrarouge
latéral ainsi que le suivi et l'évitement des obstacles. A revoir completement
-Rgb.h : Gère les animations de LED, et les alertes lumineuses. A revoir completement
pour garder que le nécessaire
-voltage.h : Mesure de la tension de la batterie, coupe les moteurs si trop basse 
-Pins.h : Regroupe les numéros de broches et le nombre des leds présentes. A garder
-KalmanFilter.cpp : calcul l'inclinaison à partir de l'accéléromètre et
le gyroscope. A garder
-KalmanFilter.h : Déclare les fonctions et les variables du filtre. A garder
-MPU6050.cpp : Initialise l'accéléromètre et le gyroscope. A garder
-MPU6050.h : Déclare les fonctions et registres du pilote MPU6050. A garder
-I2Cdev.cpp : Lecture/Ecriture des données sur le bus I2C. A garder
-I2Cdev.h : Déclare les fonctions de communication I2C. A garder
-MsTimer2.cpp : Objet qui va déclencher le calcul de l'équilibre toutes
les 5ms. A garder
-MsTimer2.h : Déclare les fonctions de configuration et de commande du timer.
A garder
-PinChangeInt.h : Gère les interuptions utilisées par l'encodeur droit et
le capteur ultrason. A garder
-Adafruit_NeoPixel.cpp : Envoie les commandes de trames pour les leds Rgb
programmables de la série NEOPIXEL (WS28...). A garder
-Adafruit_NeoPixel.h : Déclare les fonctions pour la commande des leds programmables. A garder
-helper_3dmath.h : Calculs de vecteurs et quaternions. A supprimer car non 
utilisé
-.vscode/arduino.json : fichier de configuration vscode. (A supprimer selon l'IDE utilisé)
-.vscode/c_cpp_properties.json : fichier de configuration vscode. A supprimer selon le besoin

Pour le fichier Tumbbler.ino, les fonctions et leur rôle sont cités ci-dessous :
 
setup() : Initialise le port série à 9600 baud/s. Initialise le bouton, ainsi que 
les capteurs, les LED, la mesure de tension et l’asservissement.
loop() : Execute les fonctions de lecture principales, boutons, commandes bluetooth, 
déclenche les mesures ultrasonores et tension de la batterie. Actualise les modes
de fonctionnement et les leds. Envoie l'angle de Kalman estimé sur le port série.
Déclenche le démarrage automatique à 2s d'execution. 
keyEventHandle() : Oriente les commandes du boutons ou bluetooth pour choisir un
déplacement, changer de mode, régler les leds, déclencher le rebond et le démarrage.
setMotionState() : Assigne les valeurs de consignes de vitesse linéaire et angulaire.
Gère aussi les transitions de démarrage et la sortie de l'état d'arrêt selon un temps
donné et l'inclinaison.
functionMode() : Change la logique de mouvement utilisé pour déplacer le robot, 
soit suivi, évitement. La partie IRREMOTE est vide.
 
Les autres fichiers apportent des fonctions de calculs ou d'initialisation.
 
A première vue, le plan d'épuration se ferait en plusieurs étapes :
-refactoriser le fichier Tumbbler.ino, pour mieux se représenter la boucle d'execution principale
-refactoriser ou déplacer une partie de la logique de Tummbbler.ino et de certains fichiers 
comme Ultrasonic.h et BalanceCar.h
de manière à bien identifier les responsabilités et surtout pour pouvoir tester certains
blocs de logique de manière unitaire. A terme, le code doit pouvoir être maintenu 
de manière singulière sans que l'ajout de fonctionalitées nécessitent des changements 
à plusieurs endroits différents du code. 
Si possible enforcer de la programmation objet, et des interfaces précises.
Un changement dans le code ne doit pas avoir d'impact importants ailleurs dans le code.
Un changement dans les domaines doit pouvoir se faire de manière directe, les blocs logiques
doivent pouvoir être modulaires, que ce soit étendre la communication IR/Bluetooth,
l'enregistrement des données, un nouveau mode de fonctionnement, une nouvelle sécurité. 
Un domaine doit pouvoir remplacer sa source par une source fictive sans que son comportement
change.

Un plan d'épuration peut être réalisé, pour guider les modifications à faire sur le code, ainsi que les ajouts globaux, comme un sous-dossier
pour les tests, qui peuvent être unitaires ici.

refactoriser Tumbbler.ino en plusieurs fois :
-isoler dans des fonctions ce qui ne l'est pas encore
-isoler des fonctions élémentaires utilisées à plusieurs endroits
(timers, assignation, leds)
-déplacer la logique de façon à visualiser de manière compacte, 
ce que ce fichier execute
-définir des constantes pour ce qui n'est pas encore défini
comme constante et qui devrait l'être
-faire remonter des informations, soit par le port série, soit par 
l'enregistrement d'un fichier texte. Programmer des routines de test,
des différents modes d'éxecution, avec arrêt programmé et enregistrement 
de données
-avoir un fichier final où la définition des constantes, des broches, 
soit séparées des fonctions utilitaires et fonctions principales, et les fonctions setup() et loop() soit compactes et bien visibles

une fois ce fichier refactorisé, on peut commencer la refactorisation
des fichiers plus calculatoires comme BalanceCar.h et KalmanFilter.h




couleur des références
harmoniser les diagrammes
(plus simples)

en charge et en repos, à vide
comment les bus 5v sont (propre ou dégeulasse)
faire tableau 



=======
>>>>>>> refs/remotes/origin/active-development
