# Configuration Memoire du C64 pour débuter avec HappyC64


Il est peut être bon de modifier des paramètres mémoire du Commodore 64 quand on programme avec la librairie _HappyC64_. 


Nativement le _vic II_ est positionné à l'adresse **$0**. La mémoire écran à **$400**. Le programme débute en **$801**, avec l'adressage des 16ko du Vic, ça coince beaucoup pour le codage du programme + la mise en place de vos patterns !

Je propose de déplacer le vic à l'adresse **$8000** avec la fonction **set_vic_bank(1)**, de déplacer le mémoire écran au début de l'adressage video du vic en **$8000** aussi avec la fonction **set_adresse_screen_memory(0)**, et de déplacer le pointeur de character en **$8800** avec **set_location_character(2)**

Ceci est une possibilité.
Il est possible aussi d'envoyer le screen memory à la fin de l'adressage du vic avec **set_adresse_screen_memory(240)** ce qui fait la mémoire écran en **$BC00** et pourquoi pas réserver la table des 256 caractères juste avant en **$B000** avec la commande **set_location_character(12)**
Ne pas oublier non plus de garder de l'espace pour vos patern de sprite qui se calcule en  **adresse du vic + (pointeur de sprite * 64)** 

Ceci est bien sur deux idées qui me semble pratique pour coder avec _HappyC64_. D'autre combinaison sont possibles en fonction de votre stratégie de codage.

Attention, si vous réalisez des programmes en cartouche traditionnel (pas la méthode cartouche 64ko de copie de mémoire) , ne pas placer le vic II à l'adresse **$8000** qui est l'emplacement de ses derniers. L'adresse **$4000** semble être un choix judicieux pour ce cas la.