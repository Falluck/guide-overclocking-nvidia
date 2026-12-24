# Guide d'overclocking des cartes graphiques Nvidia

> Traduction française du guide [Nvidia Overclocking](https://github.com/LunarPSD/NvidiaOverclocking) de **LunarPSD**, publié sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Modifications : texte et deux images traduits de l'anglais, mise en forme harmonisée, quelques coquilles corrigées et ajout d'une étape sur memtest_vulkan. Cette traduction n'est ni officielle ni approuvée par l'auteur d'origine.

# Table des matières

1. [Prérequis et tests de stabilité](#prérequis-et-tests-de-stabilité)
   1. [Préparation](#préparation)
   2. [Logiciels d'overclocking](#logiciels-doverclocking)
   3. [Logiciels de surveillance](#logiciels-de-surveillance)
   4. [Benchmarks](#benchmarks)
      1. [Recommandés](#recommandés)
      2. [À éviter](#à-éviter)
2. [Comprendre l'overclocking](#comprendre-loverclocking)
   1. [Que sont l'overclocking et l'undervolting ?](#que-sont-loverclocking-et-lundervolting-)
   2. [Avantages de l'overclocking et de l'undervolting](#avantages-de-loverclocking-et-de-lundervolting)
   3. [Overclocking ou undervolting ?](#overclocking-ou-undervolting-)
   4. [Définitions des limites de performances dans HWiNFO](#définitions-des-limites-de-performances-dans-hwinfo)
   5. [Idées reçues](#idées-reçues)
3. [Overclocking](#overclocking)
   1. [Trouver la fréquence du GPU](#trouver-la-fréquence-du-gpu)
   2. [Trouver la fréquence de la mémoire](#trouver-la-fréquence-de-la-mémoire)
4. [Undervolting](#undervolting)
   1. [Trouver une tension](#trouver-une-tension)
   2. [Affiner la tension](#affiner-la-tension)
5. [Flasher un VBIOS](#flasher-un-vbios)
   1. [Informations sur les VBIOS](#informations-sur-les-vbios)
   2. [Comment flasher un VBIOS](#comment-flasher-un-vbios)
   3. [Dépannage du VBIOS](#dépannage-du-vbios)
6. [Divers](#divers)
   1. [Corriger un démarrage en boucle](#corriger-un-démarrage-en-boucle)
   2. [NVCleanstall/DDU](#nvcleanstallddu)
7. [Trucs et astuces](#trucs-et-astuces)

# Prérequis et tests de stabilité

## Préparation

1. Téléchargez [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards) et définissez une courbe de ventilation : Propriétés -> Ventilateur -> Activer le mode utilisateur du contrôle automatique du ventilateur. Réglez-la aussi haut que possible, tant que le bruit reste supportable. Une courbe de ventilation élevée est toujours préférable pour les benchmarks, mais les mêmes réglages d'overclocking ne seront pas forcément stables avec des ventilateurs plus lents.

   <img alt="Exemple de courbe de ventilation" src="images/courbe-ventilation.png" width="361">

2. Toujours dans les paramètres, allez dans Interface d'utilisateur -> Propriétés graphique de l'interface et choisissez un skin, par exemple MSI Cyborg Afterburner : le guide sera plus facile à suivre.
3. Téléchargez [HWiNFO](https://www.hwinfo.com/download/) et lancez-le en mode « Sensors-only » (capteurs uniquement).

   ![image](https://user-images.githubusercontent.com/69487009/155072633-1e3f814e-3350-4043-8640-b36f842d52c6.png)

4. Dans MSI Afterburner, réglez les limites de puissance (power limit) et de température (temp limit) au maximum, et donnez la priorité à la limite de puissance. Notez que les ordinateurs portables et certains GPU ne peuvent pas dépasser 100 %. Sur certains GPU, la limite de puissance peut être augmentée par un shunt mod ou en [flashant un VBIOS dont la limite de puissance est plus élevée](#flasher-un-vbios).

   ![image](https://user-images.githubusercontent.com/69487009/155073843-d60e666a-f3b8-4422-91a8-e331f663270b.png)

5. Si vous avez un GPU Lovelace, désactivez l'ECC dans le panneau de configuration Nvidia pour gagner en performances (à confirmer par d'autres tests).

   ![image](https://i.postimg.cc/Px8GdbbN/01-lovelace-ecc.png)

## Logiciels d'overclocking

* [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards) : c'est le logiciel le plus utilisé et le plus robuste. Les autres peuvent manquer de certaines fonctionnalités et ne sont généralement pas recommandés.

## Logiciels de surveillance

* [HWiNFO](https://www.hwinfo.com/download/) : c'est le logiciel de surveillance le plus utilisé, car il affiche les valeurs de tous les capteurs disponibles. Il est excellent pour overclocker le CPU, la RAM et le GPU.
* [GPU-Z](https://www.techpowerup.com/download/techpowerup-gpu-z/) : ce logiciel indique le modèle, le VBIOS et les caractéristiques matérielles de votre GPU.
* [OCCT](https://www.ocbase.com/download) : OCCT effectue des tests de charge tout en affichant les valeurs des capteurs fournies par HWiNFO. Il peut aussi remplacer HWiNFO.

## Benchmarks

### Recommandés

* L'un des meilleurs tests de charge consiste tout simplement à jouer. Malheureusement, il n'existe pas de test de charge concluant pour les GPU en dehors d'OCCT, et jouer est un excellent moyen de détecter une instabilité. On parle d'instabilité en cas de plantages d'applications, de blocages, de plantages du pilote, d'écrans bleus (BSOD), de saccades importantes ou d'extinctions.
* [Superposition](https://benchmark.unigine.com/superposition) : ce benchmark sollicite bien le GPU et la VRAM et détecte efficacement les instabilités. Utilisez Superposition pour obtenir des scores fiables et repérer les baisses de performances. Choisissez un préréglage qui remplit la VRAM au maximum *sans la dépasser.* <img align="center" src="https://i.postimg.cc/RZXxdZVC/02-superposition-vram.png">

  ![image](https://user-images.githubusercontent.com/69487009/155036041-4eed7d4b-1103-4d88-876c-d5878cbaf70e.png)

* [3DMark](https://store.steampowered.com/app/223850/3DMark/) : très répandu, il sollicite bien le GPU et détecte lui aussi efficacement les instabilités. Il n'est toutefois pas recommandé pour repérer les baisses de performances, car ses scores varient beaucoup ; Superposition donne des scores plus précis. Une version de démonstration est téléchargeable gratuitement. Lancez le benchmark Time Spy, qui est le test le plus pertinent.

  ![image](https://user-images.githubusercontent.com/69487009/156465473-db75ddc7-13ed-45aa-bce9-6154aeb50d88.png)

* [OCCT](https://www.ocbase.com/) : c'est le meilleur test pour trouver des erreurs et solliciter le GPU. Il demande cependant des réglages minutieux, et il faut du temps pour trouver le bon équilibre, car le GPU atteint sa limite de puissance et se bride (power throttling) avec les réglages d'origine. Veillez aussi à ne pas éteindre votre écran, car cela fait planter certains pilotes graphiques.

  * V10 : allez dans l'onglet 3D Standard de la section Test. Activez la détection d'erreurs et réglez la complexité des shaders sur 8. Diminuez ensuite la limite d'utilisation du GPU (%) jusqu'à ce que le bridage par la limite de puissance soit à peine présent (5 % du temps). Cliquez alors sur Start et laissez tourner pendant une heure.

    ![image](https://i.postimg.cc/3rmM6BJc/03-occt-standard.png)

  * V11 : allez dans l'onglet 3D Adaptive de la section Test et reprenez les valeurs de la capture d'écran ci-dessous. Vous pouvez les adapter à votre GPU, notamment les intensités minimale et maximale. Cliquez ensuite sur Start et laissez tourner pendant une heure.

    ![image](https://i.postimg.cc/gjvfZYTW/04-occt-adaptive.png)

### À éviter

* Furmark : consomme beaucoup d'énergie et ne teste pas efficacement, à cause des températures élevées et du bridage par la limite de puissance.
* Kombustor : même problème que Furmark.
* Heaven : ce programme de test très ancien (13 ans) sollicite peu le GPU. Il peut néanmoins être utile, car il peut tourner en boucle et en arrière-plan gratuitement. Je ne le recommande pas, sauf si vous voulez le laisser tourner longtemps en arrière-plan. Si vous décidez de l'utiliser, vos réglages devraient ressembler à ceci :

  ![image](https://user-images.githubusercontent.com/69487009/155033902-2cc5dc72-f71a-48f2-b3b4-5fe1c069b65d.png)

# Comprendre l'overclocking

## Que sont l'overclocking et l'undervolting ?

* L'overclocking consiste à augmenter les fréquences et les performances, généralement au prix d'une chauffe plus importante et d'une stabilité moindre. Pour un GPU, cela revient à augmenter la vitesse de fonctionnement du cœur et de la VRAM, c'est-à-dire respectivement la fréquence du GPU (core clock) et celle de la mémoire (memory clock). L'undervolting limite la tension fournie au GPU et réduit la consommation, la tension et les températures.

## Avantages de l'overclocking et de l'undervolting

* L'overclocking peut apporter quelques images par seconde supplémentaires ou réduire les temps de calcul, pour une expérience légèrement meilleure. L'undervolting réduit les températures et les tensions, pour une expérience silencieuse et stable. Il est possible, et courant, de combiner les deux.

## Overclocking ou undervolting ?

* L'overclocking augmente généralement les températures pour gagner en performances. L'undervolting réduit les températures et la tension pour offrir des performances constantes. L'overclocking permet parfois d'atteindre une fréquence plus élevée que l'undervolting, mais elle ne sera pas forcément maintenue en charge. Les deux ont leur utilité : choisissez celui qui correspond le mieux à vos besoins. Pour les générations Ampere et Lovelace, l'undervolting est fortement recommandé, car ces cartes consomment beaucoup et atteignent très souvent leur limite de puissance, sauf si elles sont modifiées d'une façon ou d'une autre ou disposent d'une limite de puissance élevée.

## Définitions des limites de performances dans HWiNFO

* Voici la liste des abréviations et des définitions des limites de performances dans HWiNFO :

  | Limite de performances                    | Abréviation | Définition                                                                         |
  | :---------------------------------------- | :---------: | :--------------------------------------------------------------------------------- |
  | Performance Limit - Power                 | Pwr         | Le GPU a atteint la limite de puissance définie par son VBIOS et s'est bridé.      |
  | Performance Limit - Thermal               | Thrm        | Le GPU a atteint la limite de température et s'est bridé.                          |
  | Performance Limit - Reliability Voltage   | vRel        | Tension trop élevée pour les températures actuelles.                               |
  | Performance Limit - Max Operating Voltage | VOp         | Le GPU a atteint la limite de tension définie par son VBIOS.                       |
  | Performance Limit - Utilization           | Util        | Le GPU n'est pas à pleine charge.                                                  |

## Idées reçues

* « L'overclocking est dangereux » : sur les GPU Nvidia modernes, l'augmentation de la tension est verrouillée, sauf avec un VBIOS modifié ou une modification physique de la carte. La tension de votre carte reste donc sûre, et augmenter les fréquences ne la fera pas monter à des valeurs dangereuses.
* « Trop overclocker est dangereux » : on ne peut pas trop overclocker un GPU moderne doté d'un verrouillage matériel de la tension et d'un VBIOS normal. Un overclocking n'est « mauvais » que s'il est instable, ce que les tests de stabilité permettent de corriger.
* « L'undervolting réduit les performances » : l'undervolting améliore les performances lorsque la carte est limitée par la puissance, et réduit les températures dans les autres cas (gain de 12,5 MHz (Pascal) à 15 MHz (Turing, Ampere et Lovelace) par tranche de 5 °C en moins).
* « Le réglage Core Voltage augmente la tension utilisée » : ce curseur n'a généralement pas beaucoup d'effet. Il rend la courbe tension/fréquence (V/F) plus agressive et pousse le GPU à utiliser les points de tension les plus élevés, dans les limites de sécurité de la carte, mais il ne fonctionne pas sur la plupart des cartes modernes.
  * Une méthode d'undervolting courante consiste à faire glisser le point correspondant à la tension voulue jusqu'à la fréquence souhaitée. Cette méthode [n'est pas optimale](https://www.youtube.com/watch?v=RH3FZXvBkiE), car la fréquence effective est alors inférieure à la fréquence affichée. Utilisez plutôt le curseur d'Afterburner pour modifier les fréquences.

    <img align="center" src="https://i.postimg.cc/YS0KsBh6/05-effective-clock.png">

    <img align="center" src="https://i.postimg.cc/LsWKdQ1r/06-core-clock.png">
* « Il existe un overclocking idéal ou maximal pour une carte donnée » : non. Chaque puce est physiquement différente et réagira différemment à l'overclocking. Il est donc déconseillé de copier les réglages d'autrui : vous pourriez avoir encore de la marge, ou au contraire obtenir un résultat instable.
* « L'undervolting réduit les fréquences effectives sur Lovelace » : cette idée reçue vient d'un undervolting mal réalisé. Le problème n'apparaît pas si l'undervolting est fait correctement.

# Overclocking

* **Avant de continuer, assurez-vous d'avoir lu la section [Préparation](#préparation) du guide.**
* Vous pouvez combiner overclocking et undervolting, ou choisir l'un des deux. La combinaison des deux offrira toutefois de meilleures performances.

## Trouver la fréquence du GPU

1. Ouvrez Afterburner et réglez le décalage (offset) de la fréquence du GPU (Core Clock) sur +75 comme point de départ. Cette valeur est généralement stable, et 75 MHz correspond à la fois aux paliers de 12,5 MHz de Pascal et aux paliers de 15 MHz de Turing, Ampere et Lovelace.

   ![image](https://user-images.githubusercontent.com/69487009/155863420-bc3c3d17-07b9-4992-b3d6-1550352a7bbd.png)

2. Appliquez les réglages <img align="center" src="https://user-images.githubusercontent.com/69487009/155014073-4aac5d7b-91d6-4b96-abd1-ab51287cb248.png"> et enregistrez-les <img align="center" src="https://user-images.githubusercontent.com/69487009/155004968-6f7ee82e-1575-4605-9932-644e5d702d45.png"> dans un profil. <img align="center" src="https://user-images.githubusercontent.com/69487009/155006086-5e300602-f099-4c6e-a3bf-29962b2905d2.png">

3. Cliquez sur ce bouton <img align="center" src="https://user-images.githubusercontent.com/69487009/155013987-f6c7f084-c4cb-4804-bc98-1786056959a7.png"> pour appliquer l'overclocking au démarrage.

4. Testez l'overclocking et vérifiez qu'il est stable dans les benchmarks comme dans les jeux. Surveillez les températures avec HWiNFO et restez sous 80 °C pour le GPU et sous 95 °C pour le point chaud (hotspot). L'instabilité se manifeste par des plantages d'applications, des blocages, des plantages du pilote, des écrans bleus (BSOD), des saccades importantes et des extinctions.

5. Si tout est stable, augmentez la fréquence du GPU par paliers de +15 MHz (Turing, Ampere et Lovelace) ou +12,5 MHz (Pascal), avec le curseur ou en saisissant une valeur. Si les benchmarks ou les jeux plantent, diminuez la fréquence d'autant et recommencez les tests jusqu'à obtenir un résultat stable. Les températures et les limites de puissance seront toujours des facteurs limitants. Il n'y a pas de « limite » prédéfinie à l'overclocking : vous saurez que vous l'avez atteinte lorsque des erreurs ou des plantages surviendront dans les tests de charge et les jeux. N'oubliez pas qu'un overclocking peut être stable dans un jeu et pas dans un autre.

## Trouver la fréquence de la mémoire

* Après avoir suffisamment testé l'overclocking du GPU et confirmé sa stabilité, vous pouvez augmenter la fréquence de la mémoire (Memory Clock).

  ![image](https://user-images.githubusercontent.com/69487009/155074055-b1c4fab6-7f5f-4cc5-9bb6-f10a564705b5.png)

1. Commencez avec un décalage de 500 MHz pour la mémoire, puis augmentez par paliers de 50 à 100 MHz. La fréquence de la mémoire peut généralement monter bien plus que celle du GPU (parfois même de plus de 1000 MHz).

2. Pour tester la stabilité de la mémoire, recherchez les baisses de performances et les artefacts. Si le score baisse ou si des artefacts visuels apparaissent, réduisez la fréquence de la mémoire de 50 à 100 MHz et recommencez le test. Le benchmark recommandé pour repérer les baisses de performances (GDDR6X) est [Unigine Superposition](https://benchmark.unigine.com/superposition), car ses scores sont réguliers.

   <img alt="Performances selon la fréquence de la mémoire" src="images/frequence-memoire-performances.png" width="620">

   1. Voici quelques exemples d'artefacts :

      ![image](https://user-images.githubusercontent.com/69487009/156505132-831c5bbe-a475-4bc5-9065-e5230612cb8e.png)

      ![image](https://user-images.githubusercontent.com/69487009/156505872-97d4ee36-6799-4c36-a9b1-d5672827fcba.png)

3. Vérifiez ensuite l'absence d'erreurs avec [memtest_vulkan](https://github.com/GpuZelenograd/memtest_vulkan), un outil gratuit et open source qui sollicite la VRAM et vérifie que les données relues sont correctes. Il détecte des erreurs qui ne provoquent pas forcément d'artefacts visibles ou de plantage. Il complète les benchmarks et les jeux, mais ne les remplace pas.

   > ⚠️ **Attention :** un test memtest_vulkan sans erreur ne signifie pas que la fréquence est optimale. Sur les mémoires récentes, des erreurs de transmission peuvent être corrigées par retransmission : elles font alors baisser les performances sans être signalées. Comparez les débits affichés par l'outil (en GB/sec) d'une fréquence à l'autre et vérifiez votre score dans [Superposition](https://benchmark.unigine.com/superposition). Si l'un ou l'autre baisse alors que la fréquence augmente, revenez au palier précédent.

   1. Téléchargez le fichier `.exe` depuis la [page des versions](https://github.com/GpuZelenograd/memtest_vulkan/releases/latest). Aucune installation ni aucun droit d'administrateur n'est nécessaire.
   2. Fermez les jeux et les applications qui utilisent beaucoup de VRAM, puis appliquez dans Afterburner la fréquence mémoire à tester.
   3. Double-cliquez sur le fichier `.exe`. Si plusieurs GPU sont listés, tapez le numéro de votre carte Nvidia ; sans réponse de votre part, le premier de la liste est choisi au bout de quelques secondes.
   4. Laissez tourner le test standard pendant au moins 6 minutes, le temps que la mémoire chauffe : certaines erreurs n'apparaissent qu'à chaud. Surveillez les températures avec HWiNFO. La charge s'interrompt environ 15 secondes en cours de test : c'est normal.
   5. Appuyez sur Ctrl + C pour arrêter le test, puis lisez le résultat :

      | Message affiché                                    | Signification                                                                            |
      | :------------------------------------------------- | :--------------------------------------------------------------------------------------- |
      | `Standard 5-minute test PASSed!`                   | Le test standard s'est terminé sans erreur. Un test sans limite de durée démarre ensuite. |
      | `memtest_vulkan: no any errors, testing PASSed.`   | Aucune erreur n'a été détectée avant l'arrêt du test.                                    |
      | `Error found.` ou `ERRORS FOUND`                   | Des erreurs ont été détectées : l'overclocking est instable.                             |
      | `Runtime error: ERROR_DEVICE_LOST`                 | Le GPU a cessé de répondre pendant le test : considérez l'overclocking comme instable.   |

   6. À la moindre erreur, réduisez la fréquence de la mémoire de 50 à 100 MHz, puis **relancez le test depuis le début** : certaines erreurs déjà présentes en mémoire continuent de s'afficher tant que le test n'est pas redémarré. Si des erreurs persistent aux fréquences d'origine, le problème est probablement matériel.
   7. Une fois votre fréquence maximale trouvée, faites un test plus long pour la valider. Les erreurs rares peuvent demander 2 à 3 heures de test.

* Testez l'overclocking et vérifiez qu'il est stable dans les benchmarks comme dans les jeux. Surveillez les températures avec HWiNFO et restez sous 80 °C pour le GPU et sous 95 °C pour le point chaud.
* Si tout est stable, augmentez la fréquence de la mémoire de 50 à 100 MHz ; sinon, réduisez-la par paliers de 50 à 100 MHz et recommencez les tests. Répétez l'opération jusqu'à trouver votre overclocking stable maximal.

# Undervolting

* **Avant de continuer, assurez-vous d'avoir lu la section [Préparation](#préparation) du guide.**
* L'undervolting peut être réalisé seul ou combiné à l'[overclocking](#overclocking). Augmenter la fréquence du GPU après un undervolting réinitialise la courbe : vous devrez donc refaire l'undervolting à chaque augmentation. *Cela ne s'applique pas à la fréquence de la mémoire.*

## Trouver une tension

1. Appuyez sur CTRL + F pour ouvrir l'éditeur de courbe, aidez-vous de [ce guide vidéo](https://www.youtube.com/watch?v=LPpW9yXHvOU) et partez d'une base de 900 mV. Au-delà de cette valeur, beaucoup de cartes atteindront probablement leur limite de puissance ; la dépasser n'est utile que dans certains cas, et la différence de température sera moins sensible. Vous pourrez augmenter cette valeur plus tard.
   1. Au départ, votre courbe devrait ressembler à ceci :

      ![image](https://user-images.githubusercontent.com/69487009/156475780-19ff599b-56da-4d43-ae22-3ac738e9bc05.png)

2. Sélectionnez tous les points situés après la tension voulue (900 mV) en maintenant Maj et le clic gauche pour les surligner.
3. Abaissez tous ces points en faisant glisser l'un d'eux vers le bas. Assurez-vous que le point le plus haut de la partie abaissée se trouve plus bas que le point le plus haut situé à sa gauche. (Autre possibilité : avec toute la zone sélectionnée, y compris la tension maximale souhaitée (900 mV par exemple), cliquez sur le point 900 mV, maintenez Maj et appuyez deux fois sur ENTRÉE.)

   1. Votre courbe devrait maintenant ressembler à ceci :

      ![image](https://user-images.githubusercontent.com/69487009/155075101-33097614-e25c-4678-aa7f-342abfaaedff.png)

4. Appliquez les réglages <img align="center" src="https://user-images.githubusercontent.com/69487009/155014073-4aac5d7b-91d6-4b96-abd1-ab51287cb248.png"> et enregistrez-les <img align="center" src="https://user-images.githubusercontent.com/69487009/155004968-6f7ee82e-1575-4605-9932-644e5d702d45.png"> dans un profil. <img align="center" src="https://user-images.githubusercontent.com/69487009/155006086-5e300602-f099-4c6e-a3bf-29962b2905d2.png">

5. Cliquez sur ce bouton <img align="center" src="https://user-images.githubusercontent.com/69487009/155013987-f6c7f084-c4cb-4804-bc98-1786056959a7.png"> pour appliquer l'overclocking au démarrage.

   1. Votre courbe devrait ressembler à ceci :

      ![image](https://user-images.githubusercontent.com/69487009/155066400-0bce9ab3-da3a-431e-98e5-3ba9b88271d4.png)

## Affiner la tension

1. Lancez diverses applications et divers jeux, puis vérifiez dans HWiNFO, en mode « Sensors-only », si la carte est bridée par la limite de puissance, dans la section GPU Performance Limiters.

   ![image](https://user-images.githubusercontent.com/69487009/155013749-0e22d23b-4d01-4e3a-b253-374171d38ae2.png)

2. Si la carte est bridée par la limite de puissance en jeu, baissez la tension de 25 mV et recommencez le test. Lorsque les températures vous conviennent et que ce bridage a disparu, vous avez trouvé la tension optimale. La valeur de 25 mV est un point de départ arbitraire : vous pouvez utiliser des paliers plus grands ou plus petits.

   1. Baisser la tension de 25 mV vous fait passer de 900 mV à 875 mV, et votre courbe devrait ressembler à ceci :

      ![image](https://user-images.githubusercontent.com/69487009/155066793-85249e79-b72a-492c-96a3-48d5e5fe5c21.png)

3. Continuez à baisser la tension jusqu'à ce que les températures et le bridage vous conviennent. Une tension trop basse peut entraîner une baisse de performances, car la fréquence du GPU diminue.

# Flasher un VBIOS

Cette section s'adresse à ceux qui ont déjà testé leur overclocking, mais qui veulent encore plus de marge. Flasher un VBIOS peut être très utile pour augmenter la limite de puissance et la marge d'overclocking. Cette opération peut cependant être risquée et annulera la garantie.

## Informations sur les VBIOS

* Assurez-vous que la carte dont provient le nouveau VBIOS possède les mêmes connecteurs d'alimentation que la carte que vous flashez (2x 8 broches, 1x 12 broches, etc.).
* Vérifiez que le nombre de ports HDMI et DP de la carte d'origine du nouveau VBIOS correspond à celui de la carte que vous flashez. Ce n'est pas obligatoire, mais certains ports risquent de ne pas fonctionner s'ils diffèrent.
* Après le flash, la courbe V/F et la courbe de ventilation seront différentes : votre overclocking actuel pourra donc être instable ou plus faible que d'habitude, et les vitesses des ventilateurs pourront changer.
* Une coupure de courant pendant le flash risque de rendre votre carte inutilisable (« brick »), comme pour le flash du BIOS d'une carte mère.

## Comment flasher un VBIOS

* Téléchargez [GPU-Z](https://www.techpowerup.com/gpuz/) et allez dans Advanced -> NVIDIA BIOS -> Power Limit -> Maximum.

  ![image](https://user-images.githubusercontent.com/69487009/155074239-f430056b-6141-4d60-8ff5-03e7350875b7.png)

* Après avoir suivi les étapes ci-dessus, allez [ici](https://www.techpowerup.com/vgabios/) et cherchez un VBIOS adapté à votre carte, avec une limite de puissance plus élevée.

  ![image](https://user-images.githubusercontent.com/69487009/155030699-7616020e-ac97-4ae0-9b26-9bd0ff8a379c.png)

* Il existe des VBIOS XOC avec une limite de puissance de 1000 W, mais ils sont fortement déconseillés, sauf si vous savez ce que vous faites et disposez d'un refroidissement et d'une alimentation suffisants.
* Une fois le VBIOS trouvé, téléchargez-le, ainsi que [NVFlash](https://www.techpowerup.com/download/nvidia-nvflash/).
* Créez un nouveau dossier, avec le nom de votre choix, dans votre dossier utilisateur. Placez-y la ROM et le contenu extrait de l'archive NVFlash. Le dossier devrait ressembler à ceci :

  ![image](https://user-images.githubusercontent.com/69487009/155030951-b4ed2a12-f5e5-4e15-a655-73116b429701.png)

* Faites Maj + clic droit dans le dossier et ouvrez le Terminal Windows ou PowerShell.
* Dans la fenêtre qui s'ouvre, tapez `./nvflash64.exe --save example.rom`
  * Deux tirets avant save.
* Tapez ensuite `./nvflash64.exe -6 ` (tapez la première lettre du nom de la ROM, puis appuyez sur Tab pour le compléter).
  * Un seul tiret avant 6.
* Tapez « y » lorsque cela vous est demandé (deux fois). Votre écran clignotera ou deviendra noir un instant.

## Dépannage du VBIOS

* Si le flash a échoué alors que vous avez vérifié tous les prérequis, tapez `./nvflash64.exe --protectoff` avant de flasher.
* Si cela échoue encore, essayez [cette version](https://www.techpowerup.com/download/nvidia-nvflash-with-board-id-mismatch-disabled/) de NVFlash.

# Divers

## Corriger un démarrage en boucle

* Maintenez la touche Maj enfoncée et cliquez sur Redémarrer.
* Dans l'écran « Choisir une option », allez dans Dépannage > Options avancées > Paramètres > Redémarrer (en anglais : Troubleshoot > Advanced options > Startup Settings > Restart). Enfin, appuyez sur `4` pour démarrer en mode sans échec.

  ![image](https://user-images.githubusercontent.com/69487009/155035875-c7a04198-6f72-45a8-8c81-af7b1bac496e.png)

* Dans MSI Afterburner, désactivez cette option pour que l'overclocking ne soit plus appliqué au démarrage. Si celle-ci est cochée, décochez-la également.

  ![image](https://user-images.githubusercontent.com/69487009/155035951-3d926aaf-ffb4-44db-9910-844f8b7ad50d.png)

## NVCleanstall/DDU

À utiliser si vous pensez que vos pilotes posent problème, ou si vous voulez un pilote plus léger.

* Téléchargez les [derniers pilotes](https://www.nvidia.com/Download/index.aspx), [DDU](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html) et [NVCleanstall](https://www.techpowerup.com/download/techpowerup-nvcleanstall/).
* Débranchez le câble Ethernet ou désactivez le Wi-Fi pour empêcher Windows d'installer des pilotes de lui-même.
* Maintenez la touche Maj enfoncée et cliquez sur Redémarrer. Allez dans Dépannage > Options avancées > Paramètres > Redémarrer.
* Enfin, appuyez sur `4` pour démarrer en mode sans échec.
* Lancez DDU, sélectionnez GPU comme type de périphérique, puis cliquez sur « Clean and restart » (nettoyer et redémarrer).
* Démarrez votre ordinateur normalement et lancez NVCleanstall.
* Choisissez « Use driver files on disk » et sélectionnez le pilote téléchargé précédemment.
* Assurez-vous que tout est décoché, sauf si vous avez besoin de PhysX ou du pilote audio HD via HDMI/USB-C.

  ![image](https://user-images.githubusercontent.com/69487009/178170410-5f59263d-37f6-4234-84d5-f2a7889b14c2.png)

* Cliquez sur Next et décochez tout, sauf « Disable Installer Telemetry & Advertising ».
* Enfin, cliquez sur Install : vos pilotes s'installeront.

# Trucs et astuces

* Le plus important dans l'overclocking est d'expérimenter : essayez par exemple d'augmenter la tension pour obtenir des fréquences plus élevées, ou de la baisser pour obtenir des températures plus basses et des fréquences plus constantes.
* Les températures sont importantes. Un GPU doit rester aussi froid que possible, pour sa longévité, le bruit et les performances :
  * Pour commencer, retirer le panneau latéral du boîtier peut améliorer les températures si le flux d'air est limité ; si c'est le cas, un boîtier mieux ventilé les améliorera considérablement.
  * Remplacez la pâte thermique du GPU par une pâte de qualité comme la NT-H2, la KPX, la GELID GC-Extreme ou la MX-4/6. Elle durera longtemps et aura un effet remarquable sur les températures. Il est essentiel d'étaler la pâte pour qu'elle recouvre toute la puce.

    ![image](https://i.postimg.cc/SR0BRXVd/07-cinebench-chart.png)

  * Retirer le carénage d'origine (deshroud) et installer des ventilateurs comme les Phanteks T30, les Noctua NF-A12x25 ou les ARCTIC P12 est aussi un excellent moyen d'améliorer les températures, car les ventilateurs d'origine sont souvent médiocres.
  * Une courbe de ventilation plus agressive pour le CPU, le GPU ou le boîtier peut améliorer le flux d'air et les températures. Montez aussi haut que le bruit reste supportable.
  * Retirer les filtres à poussière peut améliorer le flux d'air, car leurs trous ne sont pas alignés avec ceux du boîtier.
  * Certaines plaques arrière (backplates) de GPU isolent la chaleur au lieu de la dissiper ; les remplacer ou les retirer peut être bénéfique.
  * Un support de ventilateurs PCI, avec des ventilateurs soufflant directement sous le GPU, peut améliorer le flux d'air.
