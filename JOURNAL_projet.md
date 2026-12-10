# JOURNAL.md : Journal d'équipe, CEG 3536, projet final (automne 2026)

Équipe (5 membres) : Aminata Aliou, Gloria Tiendrébéogo, Mamadou Racine, Idriss Toure, Mouhammad Habiballah Diagne. Section : A01
Dépôt Git : https://github.com/mithegr8/CEG3536_Lab_AminataGloria
(copie de travail du 27 nov. aussi validée dans https://github.com/mhdiagne7/Voiture_autonome_sur_banc, dossier `CEG3536_Projet_Final/CEG3536_Projet`, commit `96171af`)
Variante L4-A attribuée : 0
Répartition : les cinq membres ont travaillé ensemble à chaque séance ; la réalisation et la validation n'ont pas été séparées par personne. Les noms indiqués dans les tableaux de rôles désignent la personne qui a écrit le module.
Les entrées datées du 8 décembre ont été écrites ce jour-là à partir des enregistrements du port série (`preuves/8dec`).
Journal du laboratoire 3 : `JOURNAL_Lab3.md`

# Partie I

## Partie I : Rôles et rotation

| Séance | Réalise | Valide | Pilote I²C écrit par chacun | Pilote SPI ou routine assembleur de chacun |
|---|---|---|---|---|
| Séance 1 (20 nov.) | Aminata, Gloria, Idriss (essais T1 à T4 sur la carte) | Racine, Mouhammad | Aminata : pilotes I²C (`i2c.c`, `ioexp.c`, `lcd.c`, `touchpad.c`) ; modification de la commande `w` avec Idriss | Aminata : `trame_xor8` (`somme.s`), `exti_l4.s` |
| Entre les séances | les cinq membres, ensemble | les cinq membres, ensemble | aucun | aucun |
| Séance 2 (27 nov.) | les cinq membres, ensemble (essais T4 à T8 sur la carte) | les cinq membres, ensemble | Idriss : suivi des erreurs consécutives par module dans `i2c.c` (E12), table des touches dans `touchpad.c` | Idriss : pilote SPI (`spi.c`) et capteur environnemental (`env.c`) |
| Séance supplémentaire (8 déc.) | les cinq membres, ensemble (T8 à T16, T18, L4-A) | les cinq membres, ensemble | commande `l` (registres du TouchPad), correction de `l4a_defaut.c` | aucun |

## Partie I : Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Pas de l'horloge I²C | (PRESC + 1) / 4 MHz | (0 + 1) / 4 MHz = 250 ns | T1 |
| SCL bas / SCL haut | (SCLL + 1) × pas / (SCLH + 1) × pas | 20 × 250 ns = 5,0 µs (min. 4,7) / 16 × 250 ns = 4,0 µs (min. 4,0) | T1 |
| Fréquence SCL (avec les délais de synchronisation) | 1 / (5,0 + 4,0 µs + synchronisation ≈ 1 µs) | ≈ 100 kHz, un peu moins (exigé : 90 à 100 kHz) | T1 |
| TIMINGR retenu | PRESC = 0, SCLDEL = 4, SDADEL = 2, SCLH = 0x0F, SCLL = 0x13 | 0x00420F13 | T1 |
| Durée d'une écriture de deux octets de données | 29 bits (START, adresse, 2 octets, ACK, STOP) / fréquence SCL | prévu ≈ 290 µs ; mesuré au DWT : 1501 cycles = 375 µs, logiciel compris | T1 (DWT) |
| Débit SPI | PCLK2 / 2^(BR + 1) | BR = 001 : 4 MHz / 4 = 1 MHz | T7 |
| Registres SPI1 attendus | CR1 = MSTR \| BR_0 \| SPE \| SSI \| SSM ; CR2 = DS 0111 \| FRXTH | CR1 = 0x34C ; CR2 = 0x1700 ; SR au repos = 0x0002 | T7 |
| Pire cas de réécriture du LCD | 32 caractères × (position + caractère) × 1 tick | 64 ms (< 70 ms) | T3 |
| Rafraîchissement du tableau de bord | `TABLEAU_PERIODE_MS` | 50 ms, soit 20 Hz (E3 exige au moins 2 Hz) | T3, T10 |
| Transactions I²C par seconde au repos | commutateurs toutes les 10 ms ; DEL et LCD seulement sur changement | ≈ 100 par seconde, compteur `i2c_transactions()` lu par la commande `o` | T10 |
| Délai PIR → commande nulle | horodatage de la ligne `E,…,9,2` − horodatage de `E,…,9,1` | exigé < 100 ms ; mesuré 2 ms (27 nov.), 1 ms et 1 ms (8 déc.) | T6 |

## Partie I : Relevés des modules

| Module | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| Bus I²C | Adresses trouvées par `i2c_scan` | 0x2D, 0x38, 0x39, 0x3E, 0x5A (5 adresses, aucune autre) : `I,5,2D,38,39,3E,5A*09` | PROJET.docx, T1 |
| Bus I²C | I2C2->ISR après une transaction ; TIMINGR ; CR2 | ISR = 0x00000001 (TXE = 1, BUSY = 0) ; TIMINGR = 0x00420F13 ; CR2 = 0x02010472 (dernière transaction : lecture de 1 octet à 0x39, AUTOEND) | PROJET.docx, T1 (SFRs) |
| Extenseur des DEL | DEL observées | Y3 suit Touch En ; R4 s'allume avec E-Stop ; séance 2 : Y2 en AUTONOME, R1 (feu), R2 avec le PIR ; 8 déc. : Y4 (fin), R3 (défaut). Y1 (limitation) : sans photo | photos T2-c, T5, T6, T8, 8 déc. |
| Extenseur des commutateurs | Événements produits | un `E,…,10,n` par appui sur SWn, aucun au relâchement ; SW6 et SW7 ensemble : deux lignes au même instant (724257 ms) | PROJET.docx, T2 |
| LCD | Octets de commande (fonction, allumage, effacement, mode) | 0x28, 0x0C, 0x01, 0x06 : l'afficheur s'initialise et affiche les deux pages | photos T3 |
| Rétroéclairage | Registres rouge / vert / bleu (0x01 à 0x03 à l'adresse 0x2D) | rouge en ARRÊT, vert en AVANT, bleu en ARRIÈRE, rouge clignotant en URGENCE et en ARRÊT_ÉVÉNEMENT | photos T3, T6 |
| TouchPad | Lecture de l'état sur demande THI | une ligne `K,` par appui et `K,0` au relâchement : la lecture fonctionne ; séance 2 : un `E,…,8,n` par touche | PROJET.docx, T4 |
| Capteur environnemental | Identifiant lu ; page utilisée pour chaque registre | identifiant 0x61 (BME680) : sans lui, `env_init` ne lance aucune mesure, or les trames contiennent des mesures. Page 0 : identifiant (0xD0) et coefficients (0x89 à 0xA1, 0xE1 à 0xF0) ; page 1 : ctrl_hum (0x72), ctrl_meas (0x74), meas_status_0 (0x1D), données (0x1F à 0x26) | capture T6 (colonnes 14 à 16) |
| Capteur environnemental | Température / humidité / pression au repos ; écart avec le capteur analogique | 24,8 °C / 33,4 % / 986,6 hPa (trame `…,248,334,9866,…`). Capteur analogique au même instant : 44,0 à 50,7 °C, en hausse ; écart d'environ 24 °C, hors du critère de 3 °C. À l'arrêt, le même jour : 26,0 °C (1 820 mV) contre 24,8 °C, écart de 1,2 °C. Le 8 déc., moteur en marche : 24,7 à 25,0 °C pendant le trajet complet contre environ 24 °C ; l'écart du 27 nov. ne s'est pas reproduit, cause non établie | captures T6, T7 ; `A_trajet_complet.log` |
| PIR | Durée du niveau haut ; `pir_t_ms` d'un front | front retenu à `pir_t_ms` = 3 626 373 ms (`E,3626373,9,1`) ; durée du niveau haut : non relevée | capture T6 |

Table des touches (électrode → touche), relevée au débogueur :

| Électrode | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Touche | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Fn | Next |

Relevé fait avec la commande `k` (séance 1) : touches appuyées dans l'ordre 0 à 9, Fn, Next ; valeurs lues 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048 (un bit par électrode). Table reportée dans `tp_table` (`touchpad.c`).

## Partie I : Essais hôte (E11)

| Plateforme | Compilateur et version | test_evq (réussis / échecs) | test_tableau (réussis / échecs) | Date et validation Git |
|---|---|---|---|---|
| Windows 11 | gcc 4.8.1 (MinGW) | 9 / 0 | 13 / 0 | 27 nov. 2026, commit `96171af` ; 8 déc. : 11 / 0 et 13 / 0 |
| Linux | gcc 13.3.0 (Ubuntu 24.04) ; gcc 15.2.0 (Ubuntu, WSL2) | 9 / 0 | 13 / 0 | 20 nov. 2026 ; 27 nov. 2026 ; 8 déc. : 11 / 0 et 13 / 0 (gcc 15.2.0) |
| STM32 (cible) | arm-none-eabi-gcc 14.3.1 (STM32CubeIDE 2.2.0) | commande `q` : `Q,echecs=0` (8 déc.) | commande `f` : `F,echecs=0` | 20 nov. et 8 déc. 2026 |

Essai hôte de la machine à états de la partie I (`hote/test_fsm_partie1.c`, routines matérielles simulées) : 32 cas réussis, 0 échec, sur Windows (gcc 4.8.1) et Linux (gcc 15.2.0), le 27 nov. Il couvre E5 à E9 et E12 : arrêt sur PIR, Fn refusé tant que la cause est active, priorités, limitation, fin de trajet, défaut de module et acquittement par Touch En. Il est remplacé en partie II par `hote/test_fsm.c` (40 cas, 0 échec).

Cas ajoutés à `tableau_test.c` (au-delà des 6 fournis) :

| Cas | Description | Résultat |
|---|---|---|
| 7 | MARCHE_ARRIÈRE, mode MANUEL, 112,0 tr/min, plafond 30 % | réussi (hôte) |
| 8 | ARRÊT_ÉVÉNEMENT, cause DÉFAUT | réussi (hôte) |
| 9 | Fin de trajet (ARRÊT, cause FIN) | réussi (hôte) |
| 10 | Page VERROU : ligne 2 identique à la page de conduite | réussi (hôte) |
| 11 | Mesure environnementale non valide | réussi (hôte) |
| 12 | Températures négatives (capteur et analogique) | réussi (hôte) |
| 13 | Vitesse à quatre chiffres (1234,5 tr/min) | réussi (hôte) |

## Partie I : Banc de trame_xor8 (T9)

| Cas | Attendu | Obtenu | Verdict |
|---|---|---|---|
| Chaîne vide | 0x00 | 0x00 (simulateur Cortex-M) | réussi |
| « A » | 0x41 | 0x41 (simulateur Cortex-M) | réussi |
| « T,0 » | 0x48 | 0x48 (simulateur Cortex-M) | réussi |
| « 123456789 » | 0x31 | 0x31 (simulateur Cortex-M) | réussi |
| Octets 0x00 à 0xFF | 0x00 | 0x00 (simulateur Cortex-M) | réussi |

Sur la carte, six trames prises dans les captures (lignes I, T et E) ont été recalculées à la main : les six sommes `*HH` sont exactes. Commande `x` sur la carte : 0 échec (8 déc.).

## Partie I : Journal des séances

### Séance 1 : vendredi 20 novembre 2026, réalise : Aminata, Gloria, Idriss ; valide : Racine, Mouhammad

- Objectifs : pilote I²C et balayage (E1, T1), extenseurs (E2, T2), LCD et rétroéclairage (E3, T3), TouchPad (E4, T4), premières commandes du TouchPad (E5, T5).
- Fait :
  - T1 réussi : 5 adresses trouvées, TIMINGR = 0x00420F13, écriture de 2 octets mesurée au DWT, écriture vers une adresse vide refusée (NACK) et comptée, bus libre ensuite.
  - T2 : un événement par appui sur un commutateur, aucun au relâchement ; deux commutateurs ensemble donnent deux événements ; DEL Y3 (Touch En) et R4 (E-Stop) vérifiées.
  - T3 : les quatre états affichés avec la bonne couleur (photos), page des capteurs par SW8, test du formatage sur la cible `F,echecs=0`.
  - T4 : relevé de la table des touches avec `k` (les 12 touches répondent).
- Décisions :
  - une seule transaction I²C par tick, par priorité : TouchPad sur THI, commutateurs toutes les 10 ms, DEL si l'image change, balayage, LCD un caractère à la fois ;
  - aucune transaction I²C dans une interruption : PIR et THI lèvent seulement un drapeau ;
  - la commande `w` a été modifiée par Aminata et Idriss pour faire, en une fois, la mesure DWT d'une écriture de 2 octets et l'écriture vers une adresse vide (lignes `W,…`).
- Difficultés et solutions :
  - la console de STM32CubeIDE affiche les trames mais n'envoie pas les caractères tapés : les commandes ont été envoyées depuis un terminal série externe sur COM4 ;
  - les trames T arrivent toutes les 283 ms au lieu de 200 ms et la colonne `ticks_perdus` augmente de 83 par trame : la boucle prend plus de 1 ms par tour. Cause probable : le formatage des deux lignes du LCD à chaque tick (4 MHz, code -O0). Correction préparée : appeler `tableau_step` toutes les 50 ms.
- Mesures :
  - écriture de 2 octets : 1501 cycles = 375 µs. Ce temps comprend le logiciel (appel, attentes, -O0) : 29 bits / 375 µs = 77 kHz est une borne inférieure du débit. Débit attendu d'après TIMINGR : environ 95 kHz ;
  - adresse vide : statut 1 (NACK), erreurs + 1, busy = 0 ; la colonne `i2c_erreurs` des trames passe de 0 à 1 puis reste stable.
- Validations Git : `<à compléter>`

### Entre les séances : travail sur hôte

- Fait :
  - `tableau.c` et `test_tableau` : 13 cas réussis sur l'hôte ;
  - code de la séance 2 écrit sur l'hôte avant la séance (27 nov., matin) : `spi.c`, `env.c`, extension de `fsm.c` (ARRÊT_ÉVÉNEMENT, causes, priorités, mode AUTONOME), suivi des modules muets dans `i2c.c`, table des touches ;
  - correction de la boucle principale dans `main.c` : la période de télémétrie et la fenêtre de vitesse sont mesurées sur `ticks_ms`, et `tableau_step` est appelé toutes les 50 ms. Nouvelle commande `p` (`boucle_max_cycles`, `ticks_perdus`) ;
  - première table `automate.json` vérifiée (voir Partie II : Automate) ;
  - lecture de `l4a_defaut.c` : `<à compléter>`.
- Validations Git : commit `96171af` (27 nov.), dépôt Voiture_autonome_sur_banc.

### Séance 2 : vendredi 27 novembre 2026, réalise et valide : les cinq membres, ensemble

- Objectifs : SPI et capteur environnemental (E7, T7), PIR (E6, T6), mode autonome et priorités (E8, E9, T8), télémétrie contrôlée (E10, T9), L4-A, robustesse (E11, E12, T10), démonstration intermédiaire.
- Fait :
  - E11 : avec la nouvelle boucle, les trames arrivent toutes les 200 ms (ticks 3623450, 3623650, 3623850…), mais `ticks_perdus` augmente encore d'environ 4 par trame (41900 à 41980 sur la capture T6) : E11 n'est pas respecté. (Correction du 7 déc. : une version précédente de ce journal indiquait 0 par erreur de lecture, en confondant cette colonne avec `i2c_erreurs`.)
  - T4 : les 12 touches donnent `E,…,8,0` à `E,…,8,11` ; message « VERROU » quand le TouchPad est verrouillé (photo) ;
  - T5 : plafond 100 → 50 → 90 → 100 % avec les touches 5, 9 et 0, affiché sur le LCD (`C050% … P5`, etc., photos) ; mode AUTONOME choisi à l'arrêt par Next/Back ; en AUTONOME, consigne 60 % (trame `T,3623450,1,1,60,60,…,1,0,100,…`) ;
  - T6 : en marche avant à 60 % (AUTONOME), main au-dessus du PIR : arrêt avec la cause OBSTACLE, bips répétés, R2, Fn refusé tant que le signal PIR est haut (photos) ;
  - T7 : le capteur environnemental mesure (24,8 °C, 33,4 %, 986,6 hPa) ;
  - T8 commencé (SW1 feu rouge) ;
  - démonstration intermédiaire faite devant l'assistant.
- Décisions :
  - ARRÊT_ÉVÉNEMENT est imposé par une fonction `evaluer_causes()` appelée à chaque tick : la cause affichée est toujours la plus prioritaire (défaut > obstacle > feu) ;
  - la sortie de ARRÊT_ÉVÉNEMENT exige que toutes les causes aient disparu, puis Fn, et ramène en ARRÊT. Touch En acquitte si le TouchPad est le module muet ;
  - un module est déclaré muet après 3 erreurs consécutives sur son adresse (`i2c_module_muet`), ce qui produit `EV_DEFAUT` ;
  - l'horodatage de la commande nulle sur obstacle est émis dans une ligne `E,<t>,9,2`, à côté de la détection `E,<t>,9,1`.
- Difficultés et solutions :
  - le nouveau projet porte le même nom (`CEG3536_Projet`) que l'ancien : retirer l'ancien du workspace avant l'import ;
  - consigne affichée différente de 50 après la touche 5 : véhicule pas en marche ou potentiomètre pas en butée (la consigne vaut le minimum entre le potentiomètre et le plafond) ;
  - le PIR s'est déclenché pendant T5 en marche arrière (bips) : comportement normal de E6 ; s'éloigner du capteur pendant les autres essais ;
  - les commandes `v` et `w` n'ont d'abord pas répondu ; `v` a répondu ensuite (capture : `V,identifiant=97`, 4290 mesures, `module_muet=0`) ;
  - température analogique à environ 48 °C au lieu d'environ 25 °C : position de S2 et `A,temp_mv` à vérifier, plateforme hors tension pour déplacer S2.
- Mesures (capteur, PIR, télémétrie, L4-A) :
  - PIR : `E,3626373,9,1` puis `E,3626375,9,2`, soit un délai de **2 ms** entre la détection et CCR1 = 0. Trame suivante `T,3626450,4,1,0,0,…,1,3,…` : état 4, cause 3, consigne et pwm à 0. La vitesse retombe de 212,1 à 0 tr/min en environ 1,2 s, par inertie ;
  - capteur environnemental : 24,8 °C / 33,4 % / 986,6 hPa ; capteur analogique : 44,0 à 50,7 °C ;
  - télémétrie : trames toutes les 200 ms ; `ticks_perdus` augmente d'environ 4 par trame (E11 non respecté) ; `i2c_erreurs` = 0 ;
  - L4-A : `<non commencé>`.
- Validations Git : commit `96171af` (27 nov.) : pilotes I²C/SPI, TouchPad, LCD, PIR, capteur environnemental, ARRÊT_ÉVÉNEMENT et priorités ; jalon J3.

## Partie I : Composante L4-A : diagnostic d'un défaut TouchPad/I²C

Variante : 0. Validation Git de la version défectueuse : `<à compléter>` ; de la version corrigée : `<à compléter>`.
Essai fait le 8 décembre 2026 sur la carte. Le pilote défectueux se branche à la compilation par `-DL4A_ACTIF=1` (`main.c`), sans toucher au pilote de l'équipe. La commande `l`, ajoutée pour cet essai, relit huit registres du TouchPad et le niveau de THI.

Symptôme : attendu, un bip et un événement `E,…,8,n` par touche autorisée. Observé : les 12 touches, essayées une par une, ne donnent ni bip, ni ligne `E`, ni ligne `K`. Le symptôme est permanent ; `i2c_erreurs` reste à 0.

Hypothèses, classées avant toute mesure (la lecture du fichier `l4a_defaut.c` a donné la première) :

| Rang | Hypothèse | Niveau | Ce qu'on observerait si elle était vraie |
|---|---|---|---|
| 1 | Électrodes non mises en service (registre 0x5E) | configuration du composant | 0x00 = 0, 0x01 = 0, THI reste à 1 ; nombre d'électrodes de 0x5E = 0 |
| 2 | Adresse ou protocole I²C incorrect | adressage et protocole | code d'erreur à la relecture, `i2c_erreurs` augmente |
| 3 | Seuils ou anti-rebond inadaptés (0x41, 0x42, 0x5B) | configuration du composant | 0x5E correct, mais 0x00 = 0 avec un contact normal |
| 4 | THI (EXTI6) ou garde Touch En ne transmet pas | interruption et garde | 0x00 = 8 touche 3 tenue, sans ligne `E,…,8,3` |
| 5 | PF0 ou PF1 bloquée ou mal configurée | lignes et broches | ligne à 0 au repos, erreurs sur tous les modules |

Mesures :

| Hypothèse visée | Mesure | Résultat | Preuve |
|---|---|---|---|
| 1 | relecture de 0x5E | 128 (0x80) : 0 électrode en service | `preuves/8dec/L4A_registres_repos.txt` |
| 2 | balayage, relecture, compteur d'erreurs | 0x5A répond, huit registres relus, 0 erreur | `preuves/8dec/L4A_pilote_defectueux.log` |
| 3 | 0x41, 0x42, 0x5B, 0x5C, 0x5D | 12, 6, 17, 16, 32 | idem |
| 4 | EXTI6 au débogueur | FTSR1 = 0x41, IMR1 = 0xFF9E0245 (ligne 6 armée, front descendant), FPR1 = 0 | idem |
| 5 | GPIOF_IDR, I2C2_ISR, I2C2_CR2 | 0x3 (deux lignes à 1), 0x1, 0x02010472 | idem |

Essai discriminant, prédiction écrite avant l'essai : 8 décembre 2026, 13 h 43 min 31 s (`L4A_prediction_avant_essai.txt`).

1. Doigt maintenu sur la touche 3, relecture des registres. Si H1 : 0x00 = 0 et THI = 1. Si H4 : 0x00 = 8 sans événement.
2. Changer seulement 0x5E pour mettre 12 électrodes en service. Si H1 : les 12 touches répondent. Si H3 : rien ne change.

Résultat de l'essai : (1) touche 3 tenue 15 s : 0x00 = 0, 0x01 = 0, THI = 1 à chaque relecture. (2) Avec 0x5E = 0x8C (140) et rien d'autre de changé, les 12 touches répondent ; touche 3 tenue : 0x00 = 8.

Interprétation : H1 retenue. H2 et H5 écartées par les mesures au repos, H4 par l'essai 1 (le composant lui-même ne voit aucun toucher), H3 par l'essai 2 (seuils et anti-rebond inchangés). Avec 0x80, le composant accepte sa configuration et répond sur le bus, mais ne mesure aucune électrode.

Correction et non-régression : un octet changé dans la variante 0 de `l4a_defaut.c` (0x80 devient 0x8C). TouchPad verrouillé : touche 5 vue (`K,32`) sans événement. TouchPad autorisé : 12 touches, événements 0 à 11 (`preuves/8dec/L4A_pilote_corrige.log`).

Conclusion et limites : démontré, 0x5E suffit à expliquer le symptôme, car lui seul a changé. Supposé, les autres paramètres conviennent. Non vérifié : les signaux du bus à l'oscilloscope et une deuxième plateforme.

## Partie I : Table des états et des priorités (en vue du jalon J3)

| État | Événement (par priorité décroissante) | Condition | État suivant | Sorties (moteur, DEL, avertisseur, LCD) |
|---|---|---|---|---|
| ARRÊT | E-Stop ; défaut (SW5 en AUTONOME ou module muet) ; User ; Next/Back | défaut : aussi à l'arrêt ; Next/Back : TouchPad autorisé | ARRÊT_URGENCE ; ARRÊT_ÉVÉNEMENT (DÉFAUT) ; MARCHE_AVANT ou MARCHE_ARRIÈRE (en alternance) ; ARRÊT (mode basculé) | CCR1 = 0, STB = 0 ; DEL rouge ; « ARRET » (« FIN » après SW4) |
| MARCHE_AVANT | E-Stop ; défaut ; obstacle (PIR, ou SW2 en AUTONOME) ; feu (SW1, AUTONOME) ; fin (SW4, AUTONOME) ; User | aucun | ARRÊT_URGENCE ; ARRÊT_ÉVÉNEMENT (cause) ; ARRÊT (cause FIN) ; ARRÊT | AI1 = 1, STB = 1, rampe vers la consigne ; DEL verte ; « MARCHE » |
| MARCHE_ARRIÈRE | comme MARCHE_AVANT | aucun | comme MARCHE_AVANT | AI2 = 1, STB = 1 ; DEL bleue ; 2 bips au départ |
| ARRÊT_URGENCE | Fn ou Touch En | E-Stop relâché | ARRÊT (puis ARRÊT_ÉVÉNEMENT si une cause reste active) | CCR1 = 0, STB = 0 (dans l'ISR) ; DEL rouge clignotante ; son continu ; R4 ; « URGENCE » |
| ARRÊT_ÉVÉNEMENT | E-Stop ; cause plus prioritaire ; Fn (Touch En si le TouchPad est muet) | Fn accepté seulement si toutes les causes ont disparu | ARRÊT_URGENCE ; même état, cause remplacée ; ARRÊT | CCR1 = 0, STB = 0 ; DEL rouge ; rétroéclairage rouge clignotant ; R1, R2 ou R3 ; bips toutes les 500 ms sur OBSTACLE ; « FEU ROUGE », « OBSTACLE » ou « DEFAUT » |

Limitation (SW3 en AUTONOME, ou humidité ≥ 70 % levée sous 65 %) : sans changement d'état, la consigne est plafonnée à 30 % en AUTONOME, et Y1 est allumée.

Priorités des interruptions (valeur, justification) : E-Stop 0 (sécurité, coupe le moteur dans l'ISR) ; encodeur 1 (aucun front perdu à environ 4 400 fronts/s) ; SysTick 2 (base de temps, tolère quelques µs de retard) ; PIR 2 (drapeau et horodatage seulement ; même niveau que SysTick, l'arrêt reste bien sous 100 ms) ; THI 3 (lecture du TouchPad faite plus tard dans la boucle, aucune urgence).

## Partie I : Tableau des essais (T1 à T10)

| Essai | Date | Résultat observé | Verdict | Preuve (fichier) |
|---|---|---|---|---|
| T1 Bus I²C et balayage | 20 nov. | `I,5,2D,38,39,3E,5A*09` ; TIMINGR = 0x00420F13 ; 375 µs (1501 cycles) pour 2 octets ; adresse vide : NACK, erreur comptée, busy = 0 | réussi ; débit mesuré au DWT : 77 kHz au minimum, logiciel compris | PROJET.docx, T1 |
| T2 Extenseurs | 20 et 27 nov., 8 déc. | un `E,…,10,1` par appui sur SW1, aucun au relâchement ; 19 événements visibles sur la capture des 20 appuis ; SW6 + SW7 : deux événements ; DEL photographiées : Y2, Y3, Y4, R1 à R4 | partiel (Y1 sans photo ; un appui manquant ou hors du cadre) | PROJET.docx, T2 ; photos |
| T3 LCD et rétroéclairage | 20 nov. | ARRÊT rouge, AVANT vert, ARRIÈRE bleu, URGENCE rouge clignotant (état 3 dans les trames) ; page des capteurs par SW8 ; `F,echecs=0` | réussi | photos ; PROJET.docx, T3 |
| T4 TouchPad et garde | 20 et 27 nov. | relevé `k` : 1, 2, 4, …, 2048 pour 0 à 9, Fn, Next ; 27 nov. : un `E,…,8,n` par touche ; « VERROU » quand le TouchPad est verrouillé | réussi | PROJET.docx, T4 ; photo VERROU |
| T5 Commandes du TouchPad | 27 nov. | touches 5, 9, 0 : plafond et consigne 50, 90, 100 % avec la rampe (LCD) ; Next/Back à l'arrêt : AUTONOME, consigne 60 % | réussi | photos LCD ; capture T6 (mode 1, consigne 60) |
| T6 PIR | 27 nov., 8 déc. | `E,3626373,9,1` → `E,3626375,9,2` : arrêt en 2 ms ; 8 déc. : 1 ms, deux fois (602965 → 602966, 732376 → 732377) ; état 4, cause 3 ; R2, bips, « OBSTACLE » ; Fn refusé tant que le PIR est haut | réussi | capture T6 ; photos ; `seance_complete_2.log` |
| T7 Capteur environnemental | 27 nov., 8 déc. | identifiant 0x61 ; 24,8 °C, 32,7 %, 986,5 hPa ; souffle : 32,7 → 60,0 % en 15 s, puis 47,9 → 73,1 % ; écart de température : 1,2 °C à l'arrêt, environ 24 °C moteur en marche le 27 nov., moins de 3 °C le 8 déc. ; limitation montrée avec 80 % injectés en mode essai | réussi, sauf l'écart du 27 nov. en marche (cause non établie) | captures T7, T6 ; `seance_complete_2.log` |
| T8 Événements et priorités | 27 nov., 8 déc. | SW1 : FEU ROUGE ; SW2 : OBSTACLE ; SW3 : 250 → 102 → 250 tr/min ; SW4 : fin sans acquittement ; SW5 : DÉFAUT 5, R3, Fn refusé tant que SW5 est actif ; en MANUEL, SW1 sans effet | réussi | photos T8 ; `seance_complete_2.log` |
| T9 Télémétrie contrôlée | 8 déc. | `x` : 0 échec ; 36 s : 180 trames valides, 5,00 Hz ; `telemetrie.py` : RESULTAT OK | réussi | `T9_repos_30s.log` |
| T10 Robustesse et non-régression | 8 déc. | `d` en marche : module 62 (0x3E) déclaré muet, DÉFAUT 2, moteur coupé, module rétabli 2 s plus tard, 0 tick perdu, sortie par Fn | réussi | `T10_lcd_absent.log`, `seance_complete_2.log`, photo |

# Partie II

## Partie II : Rôles et rotation

| Période | Réalise | Valide | Module sans matériel de chacun | Routine assembleur ou intégration de chacun |
|---|---|---|---|---|
| Entre les séances 1 et 2 (prise en main de l'outil) | Idriss | les cinq membres, ensemble | Idriss : `automate.json`, séquences d'essai | aucun |
| Séance 2 (27 nov.) | voir partie I | les cinq membres, ensemble | aucun | aucun |
| Jalon J3 (27 nov.) | Idriss | les cinq membres, ensemble | Idriss : table vérifiée, contre-exemple, C généré | aucun |
| Entre les séances 2 et 3 | les cinq membres, ensemble | les cinq membres, ensemble | `trajet.c`, `regul.c`, `surv.c`, `essai.c`, `evq.c` et leurs essais hôte : `<à compléter>` | `crit.s` : `<à compléter>` |
| Séance 3 (4 déc.) | les cinq membres, ensemble | les cinq membres, ensemble | aucun | intégration de la partie II dans `main.c` et `fsm.c` : `<à compléter>` |
| Démonstration finale (4 déc.) | les cinq membres, ensemble | assistant | aucun | aucun |
| Séance supplémentaire (8 déc.) | les cinq membres, ensemble | les cinq membres, ensemble | corrections de `telem.c`, `essai.c` | `main.c` : répartition du temps, vérification au démarrage |

## Partie II : Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Fronts par fenêtre à 100 tr/min | 100 × 748 / 600 | 124,7 fronts | T14 |
| Résolution de la vitesse à 100 tr/min | 1 front / fronts par fenêtre | 0,80 %, soit 0,8 tr/min | T14 |
| Constante Q16.16 de la fenêtre de 100 ms | 600 × 65 536 / 748, arrondie | 52 569 | banc du lab. 3 |
| Fronts du trajet de référence | 105 × 748 | 78 540 fronts | T13 |
| Durée prévue du trajet de référence | somme des tours / (tr/min / 60) | 8,0 + 9,6 + 9,0 + 9,0 = 35,6 s | T13 |
| Commande initiale du régulateur à 150 tr/min | 150 × 100 / 340 | 44 % | T14 |
| Durée de masquage admise | 200 cycles / 4 MHz | 50 µs ; mesuré 37 cycles = 9 µs | T11 |
| Occupation de la file | relevée par `evq_max` (aucune prévision chiffrée avant l'essai) | 3 pendant le trajet ; 32 pendant la rafale | T11 |

## Partie II : Automate (L5-B)

| Date | Version de la table (somme) | Résultat du vérificateur | Erreurs et contre-exemples | Correction |
|---|---|---|---|---|
| 27 nov. 2026 | `automate_contre_exemple.json` | ÉCHEC, 1 erreur | invariant « aucune reprise directe » : ARRÊT_ÉVÉNEMENT --ACQUIT--> AUTONOME_AV | ACQUIT ramène en PRÊT |
| 27 nov. 2026 | `automate.json`, somme 4DE138B7 | OK, 0 erreur, 0 avis ; 9 états accessibles, 13 entrées, 117 couples explorés | aucun | aucun |

Choix de modélisation : le sens de marche est représenté par des états distincts (MANUEL_AV, MANUEL_AR, AUTONOME_AV, AUTONOME_AR), pour que l'outil vérifie que le sens ne change qu'en passant par PRÊT. Le mode choisi à l'arrêt et la cause d'un arrêt sont des variables de `fsm.c`. Entrées, par priorité décroissante : ESTOP, DEFAUT, THERMIQUE, OBSTACLE, FEU, FIN, ACQUIT, ARRET, DEPART_MAN_AV, DEPART_MAN_AR, DEPART_AUT_AV, DEPART_AUT_AR, INIT_OK. Sorties : moteur, sens, autonome, del, alarme, etat_telem.

Invariants imposés et ajoutés par l'équipe :

| Invariant | Type | Pourquoi | Résultat |
|---|---|---|---|
| Moteur interdit dans INIT, PRÊT, ARRÊT_ÉVÉNEMENT, ARRÊT_URGENCE et DÉFAUT | sortie | imposé | OK |
| Aucune reprise directe d'un arrêt ou d'un défaut vers la marche | interdit | imposé | OK |
| E-Stop mène à ARRÊT_URGENCE depuis tous les états | toujours | imposé | OK |
| Pas de passage direct de la marche avant à la marche arrière | interdit | imposé | OK |
| Pas de passage direct de la marche arrière à la marche avant | interdit | imposé | OK |
| Un défaut mène à DÉFAUT depuis tout état sauf ARRÊT_URGENCE | toujours | ajouté : priorité E-Stop > défaut | OK |
| INIT ne mène jamais à la marche | interdit | ajouté : aucune marche sans vérification des ressources (E22) | OK |
| Son continu (urgence) implique moteur arrêté | sortie | ajouté : cohérence des sorties | OK |
| Mode AUTONOME implique moteur autorisé | sortie | ajouté : Y2 seulement en marche autonome | OK |
| Aucun état piège : PRÊT reste toujours atteignable | retour | ajouté : toujours une reprise possible | OK |
| Tous les états sont accessibles depuis INIT | accessible | ajouté : aucun état mort | OK |

La priorité entre entrées simultanées (invariant imposé) est assurée par l'ordre de la liste `entrees` et par `automate_choisir()`.

Version fautive conservée : fichier `hote/automate/automate_contre_exemple.json`, rapport `hote/automate/rapport_contre_exemple.txt`, validation Git `96171af`. Cette erreur a été introduite volontairement pour éprouver l'invariant. Contre-exemple :

```
1. INVARIANT : « (impose) aucune reprise directe d'un arret ou d'un defaut vers la marche » : transition interdite ARRET_EVENEMENT --ACQUIT--> AUTONOME_AV (transition n. 13)
   contre-exemple : INIT --INIT_OK--> PRET --THERMIQUE--> ARRET_EVENEMENT --ACQUIT--> AUTONOME_AV
   suite d'entrees : INIT_OK THERMIQUE ACQUIT
```

Correspondance entre les événements de la file et les entrées du modèle (traduction faite dans `fsm.c`, intégrée pour la séance 3) :

| Événement, garde | Entrée du modèle |
|---|---|
| `EV_ESTOP` | ESTOP |
| `EV_DEFAUT` (module muet), SW5 en AUTONOME, encodeur muet ou sens inversé (E18) | DEFAUT |
| température ≥ 50,0 °C (E19) | THERMIQUE |
| PIR haut en marche, SW2 en AUTONOME | OBSTACLE |
| SW1 en AUTONOME | FEU |
| fin du dernier segment, ou SW4 en AUTONOME | FIN |
| Fn (ou Touch En) alors que toutes les causes ont disparu et que E-Stop est relâché | ACQUIT |
| User en marche | ARRET |
| User en PRÊT, selon le mode et le prochain sens | DEPART_MAN_AV / DEPART_MAN_AR / DEPART_AUT_AV / DEPART_AUT_AR |
| ressources vérifiées au démarrage (E22) | INIT_OK |

Comparaison des traces (au moins trois séquences) :

| Séquence | Pas | Hôte Windows | Hôte Linux | Cible (commande `g`) |
|---|---|---|---|---|
| `sequence1.txt` : MANUEL, sens par PRÊT, obstacle, E-Stop | 12 | identique au modèle, autotest 0 écart (gcc 4.8.1) | identique (gcc 15.2.0) | `G,echecs=0` (8 déc.) |
| `sequence2.txt` : AUTONOME, feu, fin de trajet, E-Stop | 10 | identique au modèle | identique | `G,echecs=0` (8 déc.) |
| `sequence3.txt` : INIT en défaut, thermique, défauts | 12 | identique au modèle | identique | `G,echecs=0` (8 déc.) |

## Partie II : File d'événements et sections critiques (L5-A)

| Question | Réponse de l'équipe | Preuve |
|---|---|---|
| Producteurs (gestionnaires) et consommateur | producteurs : la boucle principale et, pour la rafale `e`, EXTI15 ; les autres gestionnaires lèvent un drapeau. Consommateur unique : la boucle principale | `evq.c`, `main.c` |
| Instructions placées dans la section critique | test « pleine », réservation de la case, avance de l'indice, mise à jour de `nombre` et de `evq_max`. La case est écrite après le démasquage | `evq.c` |
| Politique de débordement retenue, et pourquoi | rejet du nouvel événement, avec comptage : un seul indice modifié à l'ajout, masquage court, aucun événement déjà accepté n'est effacé | `evq.c` |
| Mécanisme de garantie pour E-Stop et défaut | case prioritaire séparée, utilisée si la file est pleine et rendue avant tout le reste | `test_evq`, cas ajouté |
| crit_autotest (commande c) : cas réussis | `C,echecs=0` | `T11_critiques_file.log` |
| crit_max_cycles relevé | 4 déc. : 99 au repos, 532 relevé pendant T11 (ligne exacte non conservée). 8 déc., après correction : 37 au repos, en trajet et en rafale | photo du 4 déc. ; logs du 8 déc. |
| evq_max relevé | 2 au repos, 3 pendant le trajet, 32 en rafale | logs du 8 déc. |
| Rafale e : événements acceptés, refusés, consommés | 40 envoyés, 32 acceptés, 8 refusés (`C,rafale_refus=8`) ; chaque rafale fait perdre quelques ticks | `T11_critiques_file.log` |
| Délai de E-Stop pendant une rafale | E-Stop reçu (`E,363905,3,0`) pendant une série de rafales en marche, débordements de 1120 à 1152 : non perdu. Délai entre le bouton et la coupure non mesuré au DWT sur le programme final | `seance_complete_2.log` |

## Partie II : Réglage du régulateur

Consigner chaque essai, y compris ceux qui échouent : c'est la justification des gains retenus.

| Essai | Kp (Q8) | Ki (Q8) | Consigne (tr/min) | Vitesse à 2 s | Erreur (%) | Dépassement | Observation |
|---|---|---|---|---|---|---|---|
| 1 (segment 1) | 26 | 26 | 150 | 152,4 | +1,6 | pointe à 212 au démarrage | premier pas calculé pour 340 tr/min au maximum : trop fort pour ce moteur ; stabilisé en moins de 2 s |
| 1 (segment 2) | 26 | 26 | 250 | 251,9 | +0,8 | pointe à 257 | |
| 1 (segment 3) | 26 | 26 | 100 | 101,9 | +1,9 | creux à 73 | ralentissement de 250 à 100 |
| 1 (segment 4) | 26 | 26 | 200 | 198,1 | −0,9 | pointe à 203 | |

Gains retenus : Kp = 26, Ki = 26 (0,10 chacun), valeurs de départ de l'énoncé. Raison : l'erreur à 2 s est déjà inférieure à 2 % ; aucun autre couple n'a été essayé sur le banc. Relevés du 8 déc., à vide, `A_trajet_complet.log`.

## Partie II : Relevés de la partie II

| Essai | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| T13 | Distance aux changements de segment (20, 60, 75) et à la fin (105) | 20,0 ; 60,7 ; 75,2 ; 105,0 tours | `A_trajet_complet.log` |
| T13 | Reprise après un arrêt au feu rouge : distance avant / après | 59,0 / 59,0 tours ; SW6 refusé en marche | `seance_complete_1.log` |
| T14 | Erreur 2 s après chaque changement de consigne (quatre segments) | +1,6 ; +0,8 ; +1,9 ; −0,9 % | `A_trajet_complet.log` |
| T14 | Plafond abaissé pendant S2 : commande et vitesse | essayé au segment 4, pas au segment 2 : commande 30 %, 102 tr/min, puis retour à 200 sans emballement | `seance_complete_1.log` |
| T15 | Délai entre la commande s et l'état DÉFAUT | 68029 → 68539 : 510 ms, DÉFAUT 3 | `seance_complete_2.log`, photo |
| T15 | Délai entre la commande n et l'état DÉFAUT | 114874 → 115939 : 1065 ms, DÉFAUT 4 | `seance_complete_2.log`, photo |
| T16 | Limitation à 42,0 °C ; arrêt à 52,0 °C ; sortie à 25,0 °C | 102 tr/min ; THERMIQUE 23 ms après l'injection ; sortie par Fn après retour à 25 °C (valeurs injectées en mode essai) | `seance_complete_2.log`, photo |
| T18 | Initialisation : durée de INIT, ressources vérifiées | `R,ressources_ko=0`, 5 adresses trouvées ; durée de INIT non relevée. NRST en marche : moteur coupé, puis PRÊT (après correction) | `T18_demarrage.log` |
| T18 | Démarrage avec un module absent (commande d) | non essayé ; `d` essayé en marche seulement (T10) | aucune |

## Partie II : Portage (L5-C)

| | Windows x86-64 | Linux x86-64 | STM32 |
|---|---|---|---|
| Compilateur et version | gcc 4.8.1 (MinGW) | gcc 15.2.0 (Ubuntu, WSL2) | arm-none-eabi-gcc 14.3.1 |
| Options | -std=gnu11 -Wall -Wextra -O0 | -std=gnu11 -Wall -Wextra -O0 | mêmes avertissements, -Og ; `evq.c`, `telem.c`, `tableau.c` et `tableau_pres.c` en -O2 |
| Tailles : int, long, pointeur, size_t | 4, 4, 4, 4 (compilateur 32 bits) | 4, 8, 8, 8 | 4, 4, 4, 4 |
| Fichiers remplacés (couche d'adaptation) | `crit_hote.c` pour `crit.s` ; routines matérielles vides dans `test_fsm.c` et `rejeu.c` | idem | aucun |
| test_evq / test_tableau | 11 / 0 ; 13 / 0 | 11 / 0 ; 13 / 0 | `q` et `f` : 0 échec |
| test_trajet / test_regul / test_surv / test_fsm | 13, 13, 33, 40 cas ; 0 échec | 13, 13, 33, 40 cas ; 0 échec | non exécutés |
| test_automate (traces) | 3 séquences identiques | 3 séquences identiques | `g` : 0 échec |
| Rejeu de la trace « obstacle » (T6) | 24 trames, 0 écart avec la carte | idem | non fait |
| Rejeu de la trace « humidité » (T7) | 12 trames, limitation à 70,1 % ; pas de référence de la carte | idem | non fait |

Différences observées et explication : seules les tailles de `long`, des pointeurs et de `size_t` changent ; les modules utilisent des types de taille fixe. Les fins de ligne sont CRLF sous Windows. Le compilateur Windows produit du 32 bits, alors que l'énoncé demande x86-64.

## Partie II : Décision collective et désaccord (L5-D)

Décision technique prise en équipe, le 8 décembre 2026, les cinq membres présents :

| Élément | Contenu |
|---|---|
| Question à trancher | `ticks_perdus` augmentait encore d'environ 1 par trame (E11 exige 0) ; il fallait choisir comment le corriger avant la remise |
| Options envisagées | (a) baisser la cadence de la télémétrie sous 5 Hz ; (b) accepter quelques ticks perdus et le signaler ; (c) mesurer chaque partie de la boucle au DWT, puis découper le travail le plus long sur plusieurs ticks |
| Critères | respect de E10 (5 Hz) et de E11 (0 tick perdu) ; aucune transaction I²C ajoutée ; trames toujours cohérentes ; risque faible un jour avant la remise |
| Choix et raison | (c) : (a) violait E10 et (b) E11. La mesure a montré que le formatage d'une trame prenait 4 381 cycles, plus qu'un tick de 4 000 cycles. Les valeurs sont copiées d'un coup (trame cohérente), puis formatées six champs par tick |
| Résultat observé après coup | 0 tick perdu au repos (180 trames, 5,00 Hz) et pendant le trajet complet (235 trames) ; tour le plus long 3 371 cycles |

Désaccord : l'équipe n'a pas connu de désaccord réel ; tout étant nouveau pour les cinq membres, les choix ont été faits ensemble, en apprenant. Le scénario fourni (`dossier/scenario_desaccord.md`) est donc traité ci-dessous, par écrit.

| Élément | Contenu |
|---|---|
| Objet du désaccord | file pleine pendant la rafale `e` : rejeter le nouvel événement (A) ou écraser le plus ancien (B) |
| Position de chacun | A : changement limité à `evq.c`, essais existants conservés, masquage court ; B : la file garde les événements les plus récents, mais l'ajout touche les deux indices et allonge la section critique |
| Critères, dans l'ordre | 1. aucun E-Stop ni défaut perdu ; 2. masquage sous 200 cycles ; 3. risque de régression ; 4. temps disponible ; 5. facilité de preuve |
| Fait qui départage | le banc `crit_max_cycles` : avec le rejet, 37 cycles mesurés ; E14 n'exige pas de garder les événements ordinaires les plus récents |
| Issue | position A, complétée par une case prioritaire pour E-Stop et défaut (c'est la version du code). Vérifié : `q` 0 échec, rafale de 40 avec 8 refus, E-Stop non perdu pendant les rafales. À réviser si un événement ordinaire perdu devenait gênant |
| Ce que l'équipe retient | écrire les critères avant de comparer les options, et trancher par une mesure plutôt que par préférence |

## Partie II : Séances

### Séance 2 : 27 novembre 2026

- Objectifs : jalon J3 (automate vérifié, C généré, contre-exemple).
- Réalisé : `automate.json` vérifié (somme 4DE138B7, 0 erreur) ; contre-exemple conservé ; C généré dans `Core/Src` et `Core/Inc` (compile sur la cible, pas encore appelé par `fsm.c`) et dans `hote/automate/gen` ; trois séquences de traces identiques entre le modèle et le code généré, sur Windows et Linux.
- Problèmes rencontrés, hypothèses, essais : aucun
- Validations Git (auteur, identifiant, objet) : Idriss, `96171af`, partie I et jalon J3 (dépôt Voiture_autonome_sur_banc). Dépôt sur Brightspace : `Remise_J3.zip` `<date et heure à noter>`.
- À faire avant la séance 3 : brancher `fsm.c` sur `automate_transition` ; sections critiques (`crit.s`) ; trajet, régulateur, surveillances, mode essai ; finir T8 à T10 et L4-A.

### Entre les séances 2 et 3

- Réalisé : modules de la partie II écrits et essayés sur hôte : `crit.s`, file protégée, `trajet.c`, `regul.c`, `surv.c`, `essai.c`, migration de `fsm.c` vers `automate_transition` (part de chacun et de l'outil d'IA : `<à compléter>`, voir aussi « Sources et outils »).
- Validations Git : `<à compléter>`

### Séance 3 : vendredi 4 décembre 2026

- Présents, réalise, valide : les cinq membres, ensemble
- Objectifs : intégration de la partie II sur la carte, essais T11 à T18, démonstration finale.
- Réalisé : programme de la partie II chargé ; démarrage avec `R,ressources_ko=0` et trames de 24 colonnes (photos T18) ; températures à l'arrêt : 24,5 °C (analogique) contre 23,6 °C (BME680).
- Problèmes rencontrés, hypothèses, essais :
  - `crit_max_cycles` : 99 au repos, puis 532 relevé pendant T11, au-dessus de la limite de 200. Correction préparée ensuite : case écrite hors de la section critique, module en -O2 ;
  - `ticks_perdus` = 15, tour de boucle le plus long 8435 cycles (2,1 ms) : E11 non respecté. Correction préparée ensuite : aucune transaction I²C sur un tick déjà chargé.
- Validations Git : `<à compléter>`
- À faire ensuite : remesurer ces deux points, terminer T8 à T16 et L4-A.

### Démonstration finale

- Date : vendredi 4 décembre 2026, devant l'assistant, les cinq membres présents.
- Scénarios : S1 à S5, tels que demandés par l'énoncé. Résultat détaillé de chacun : `<à compléter si l'assistant a fait des remarques>`
- Questions posées et réponses à approfondir dans le rapport : `<à compléter>`

### Séance supplémentaire : mardi 8 décembre 2026

- Présents : les cinq membres
- Objectifs : remesurer E11 et E13 ; terminer T8 à T16, T18 et L4-A avec enregistrement complet du port série.
- Réalisé :
  - bancs `c`, `q`, `f`, `g`, `x` : 0 échec ; `crit_max_cycles` = 37 ;
  - trajet complet en AUTONOME (105,0 tours, 0 tick perdu), arrêt au feu et reprise, plafond au TouchPad, obstacle ;
  - T15, T16 et T10 par injection, T8 complet ;
  - L4-A, variante 0 : hypothèse 1 confirmée, correction d'un octet (section L4-A).
- Problèmes rencontrés, hypothèses, essais :
  - encore 1 tick perdu par trame à la première mesure, tour le plus long 8514 cycles. Mesure de chaque partie au DWT : formatage d'une trame 4381 cycles, transaction I²C 2263, calcul du BME680 2146, fenêtre de 100 ms 1390, écran 1164. Un tick dure 4000 cycles : la trame seule ne tient pas. Correction : valeurs copiées d'un coup, puis six champs formatés par tick. Résultat : tour le plus long 3371 cycles au repos, 0 tick perdu au repos et en trajet. Les commandes d'essai (`q`, `f`, `e`, `l`) font encore perdre quelques ticks ;
  - NRST en marche : moteur arrêté, mais démarrage en DÉFAUT 1 (`ressources_ko=8`). Cause : l'arbre tourne encore par inertie et ses fronts sont pris pour une panne d'encodeur. Correction : la vérification attend 200 ms sans front, 3 s au plus. Essai refait : `ressources_ko=0`, PRÊT ;
  - acquittement : `fsm.c` refuse maintenant Fn tant qu'une injection `s` ou `n` est active (pas encore essayé sur la carte ; le refus a été montré avec SW5) ;
  - gestes à reprendre : SW5 appuyé au lieu de SW6 (DÉFAUT 5), PIR non couvert pendant un essai (OBSTACLE).
- Non fait : Y1 en photo, rejeu sur la cible, démarrage avec un module absent, délai de E-Stop au DWT, plafond pendant S2.
- Preuves : `preuves/8dec` (enregistrements et photos).
- Validations Git : `<à compléter>` (code non encore validé dans le dépôt au moment d'écrire cette entrée).

## Vidéo de présentation (énoncé, section 7.2)

Durée visée : 7 à 10 minutes. Filmer les scénarios dès qu'ils fonctionnent, sans attendre la veille de la remise.

| Séquence | Durée prévue | Qui parle | Ce qui est montré (véhicule, afficheur, télémétrie, code) | Tournée le |
|---|---|---|---|---|
| Présentation de l'équipe, du véhicule et de l'architecture | 1 min | `<à compléter>` | plateforme et modules, deux couches assembleur et C | 8 déc. (66 s) |
| Démonstration : conduite manuelle, trajet autonome, arrêt et reprise, E-Stop, défaut injecté | 4 min | `<à compléter>` | conduite manuelle, obstacle, E-Stop, plafond à 50 %, AUTONOME, feu rouge | 8 déc. (environ 105 s) ; manquent le changement de segment, la reprise, le défaut injecté et la télémétrie |
| Explication technique 1 : file d'événements et sections critiques | 1 min 30 | `<à compléter>` | plateforme, narration | 8 déc. (environ 55 s) |
| Explication technique 2 : `<sujet>` | 1 min 30 | `<à compléter>` | | à tourner |
| Bilan : limites, ce qui serait fait autrement | 1 min | `<à compléter>` | membre face à la caméra | 8 déc. (46 s) |

Durée finale : 6 min 11 s (exigé : 7 à 10 min ; trop courte). Montage : écran titre, démonstration filmée, douze images légendées tirées des photos et mesures du 8 décembre (valeurs injectées annoncées comme telles), conclusion, écran de fin. Fichier : `CEG3536_Projet_Aliou_Tiendrebeogo_Racine_Toure_Diagne.mp4`, remis sur Brightspace. Outil : ffmpeg, lancé par Claude ; sans musique.

## Sources et outils

| Source ou outil | Usage |
|---|---|
| Compléments du laboratoire 4 et du projet | squelettes des pilotes, `bme680_comp.c` (formules de compensation Bosch, citées), programmes d'essai hôte, `l4a_defaut.c` |
| Outil `automate.py` | vérification de `automate.json`, génération de `automate_gen.c` / `.h`, simulation et comparaison des traces |
| Corrigé du laboratoire 3 (le cas échéant) | base de `main.c`, `fsm.c`, `telem.c` |
| Fiches techniques, manuel | MPR121 (TouchPad), AiP31068L (LCD), BME680 (capteur environnemental), RM0438, guide de la plateforme Leafy |
| Outils d'IA générative (outil, version, usage) ou « aucun usage » | Claude (Anthropic), Opus 5.5, via Claude Code. Séance 1 : aide au code (commande `w`) et à la préparation des essais. Ensuite, écriture de `spi.c`, `env.c`, `crit.s`, de la file protégée, de `trajet.c`, `regul.c`, `surv.c`, `essai.c`, `fsm.c`, de l'intégration dans `main.c`, de la télémétrie de la partie II, de `automate.json`, `test_fsm.c` et `rejeu.c` ; essais hôte. Le 8 déc. : programmation de la carte, envoi des commandes série, analyse des enregistrements, corrections, hypothèses et prédictions de L4-A. Rédaction de la première version du journal et du rapport, assemblage de la vidéo. Les gestes sur la carte, les observations et les photos sont de l'équipe |
