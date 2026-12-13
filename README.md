# Projet-.3
Methode numerique 2
PROJET ANSYS S4 (S4-STI-431) - JALON J2 : CONFIGURATION ET PREMIER CALCUL
Groupe : 18
Membres : NIOULA B.Dorcas, OUARME Raissa, ZAGRE Haziel W.

1. SUJET
Plaque chauffée en régime transitoire (Transient Thermal) : influence du
coefficient de convection h (5, 10 et 20 W/(m².K)) sur l'évolution de la
température d'une plaque 0,20 x 0,10 x 0,004 m soumise à un flux de 400 W/m².
Les valeurs sont des données pédagogiques du sujet, pas des données certifiées.

2. LOGICIEL
- ANSYS Workbench 2026 R1 Student : Version installée sur l'ordinateur utilisé
- Module : Thermique transitoire (Transient Thermal)
- Géométrie : DesignModeler (unité : mètre)
- Calcul et résultats : Mechanical

3. CONTENU DU ZIP
- Groupe18_Jalon2.pdf       : rapport de 2 à 3 pages (déposé séparément aussi)
- Groupe18_Jalon2.wbpz      : archive Workbench (3 cas : h = 5, 10, 20)
- README.txt                : ce fichier
- figures/                  : images des résultats (PNG)
- donnees/                  : exports des tableaux de resultas des simulations(CSV)
- calculs/                  : calculs de référence réalisés sous Excel et à la main
4. OUVERTURE DU PROJET
5. Copier le ZIP dans un dossier propre et l'extraire.
6. Lancer ANSYS Workbench.
7. Fichier > Restaurer l'archive... puis choisir Groupe18_Jalon2.wbpz
   et un dossier de destination.
8. Le schéma de projet contient 3 systèmes "Thermique transitoire" :
   A (h = 10), B (h = 5), C (h = 20) 
5. PROCÉDURE DE RECALCUL
6. Double-cliquer sur "Modèle" du système voulu : Mechanical s'ouvre.
7. Vérifier le coefficient de film dans "Convection" (5, 10 ou 20 W/m².°C),
   la température ambiante (25 °C) et le flux de chaleur (400 W/m²).
8. Réglages de l'analyse : fin de temps 8000 s, contrôle automatique des pas
   désactivé, pas de temps 80 s.
9. Cliquer sur "Solution" puis "Résoudre".
10. Lire minimum, maximum et moyenne dans les détails des résultats Température.

6. PARAMÈTRES PRINCIPAUX
- Matériau Plaque_PV : rho = 2500 kg/m3 ; c = 800 J/(kg.K) ; k = 1 W/(m.K)
- Température initiale : 25 °C uniforme
- Face avant : flux de chaleur 400 W/m2 entrant
- Face arrière : convection h, température ambiante 25 °C
- Quatre faces latérales : adiabatiques (aucune charge)
- Maillage : taille d'élément 2 mm ; 10 000 éléments ; 56 205 noeuds
- Durée : 8000 s ; pas de temps 80 s

7. PREMIÈRE VÉRIFICATION
Comparaison aux températures d'équilibre analytiques (voir PDF, tableau).
Le contrôle valide l'état final, pas le transitoire. Un seul maillage à ce
stade ; les améliorations (2e maillage, 2e pas de temps) sont prévues pour J3.

8. CONTRIBUTIONS
- NIOULA B.Dorcas :Participation à la modélisation du projet, réalisation et mise en forme du rapport au format PDF.
-OUARME Raissa : Participation à la modélisation du projet, rédaction du fichier README et dépot fini du projet.
-ZAGRE Haziel W.: Participation à la modélisation du projet, prise des photographies et réalisation des calculs préliminaires.

9. AIDES DÉCLARÉES
Guide et kit du projet S4-STI-431 (Institut 2iE). Un dévencier de 2iE a
servi de guide d'organisation et de vérification des calculs de référence ;
les simulations ont été réalisées et vérifiées par le groupe.
