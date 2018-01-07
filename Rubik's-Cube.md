#include <stdlib.h>
#include <stdio.h>
#include <time.h>

int face1 [3][3], face2 [3][3], face3 [3][3], face4 [3][3], face5 [3][3], face6 [3][3];	// Les differentes faces du cube
int couleur1, couleur2, couleur3, couleur4, couleur5, couleur6;	// Les differentes couleurs: rouge(1), bleu(2), blanc(3), jaune(4), vert(5), orange(6)
int gauche, milieu1, droite, haut, milieu2, bas; // Le positionnement face au cube

// Affiche les regles du jeu
void regles()
{ 
	printf (" Les regles d'or:/n Le but du jeu est de composer le cube de maniere a ce qu'a chacune de ses faces(le cube possede 6 faces) une couleur est presente./n Vous disposez de 6 couleurs: le bleu, rouge, vert, orange, jaune, blanc./n Le Rubik's Cube etant un jeu de competition, il est donc evident pour les plus competitif d'entre vous de le resoudre en un temps record, d'où le chrono affiche en bas a droite de l'ecran./n Alors A VOS MARQUES, PRET? CUBEZ!!");
}

// Fonction qui initialise la combinaison à	deviner
// Les 6 faces du cube ont une couleur distincte
void init()
{
	face1 == couleur1 || face1 == couleur2 || face1 == couleur3 || face1 == couleur4 || face1 == couleur5 || face1 == couleur6 && face2 == couleur1 || face2 == couleur2 || face2 == couleur3 || face2 == couleur4 || face2 == couleur5 || face2 == couleur6 && face3 == couleur1 || face3 == couleur2 || face3 == couleur3 || face3 == couleur4 || face3 == couleur5 || face3 == couleur6 && face4 == couleur1 || face4 == couleur2 || face4 == couleur3 || face4 == couleur4 || face4 == couleur5 || face4 == couleur6 && face5 == couleur1 || face5 == couleur2 || face5 == couleur3 || face5 == couleur4 || face5 == couleur5 || face5 == couleur6 && face6 == couleur1 || face6 == couleur2 || face6 == couleur3 || face6 == couleur4 || face6 == couleur5 || face6 == couleur6;
}

// Fonction qui melange la combinaison initiale
void melanger()
{ 	
		face1=rand()%6;
		face2=face1;
		face3=face1;
		face4=face1;
		face5=face1;
		face6=face1;
		
while (face2 == couleur1 || face2 == couleur2 || face2 == couleur3 || face2 == couleur4 || face2 == couleur5 || face2 == couleur6)
{ 
	face2==rand()%6;
}
while (face3 == couleur1 || face3 == couleur2 || face3 == couleur3 || face3 == couleur4 || face3 == couleur5 || face3 == couleur6)
{ 
	face3==rand()%6;
}
while (face4 == couleur1 || face4 == couleur2 || face4 == couleur3 || face4 == couleur4 || face4 == couleur5 || face4 == couleur6)
{ 
	face4==rand()%6;
}
while (face5 == couleur1 || face5 == couleur2 || face5 == couleur3 || face5 == couleur4 || face5 == couleur5 || face5 == couleur6)
{
	face5==rand()%6;
}
while (face6 == couleur1 || face6 == couleur2 || face6 == couleur3 || face6 == couleur4 || face6 == couleur5 || face6 == couleur6)
{
	face5==rand()%6;
}
}

// Fonction qui demande au joueur d'entrer une combinaison
// Si le joueur essaie un mouvement impossible, on demande alors un mouvement possible
void jouer()
{ 
	int nb1,nb2,nb3,nb4;
	printf ("Veuillez entrer un chiffre entre 0 et 7 \n");
   
	scanf ("%d", &nb1);
	
   while(nb1<0 || nb1>7)
	{
		printf("Cet entier n'est pas compris entre 0 et 7 \n");
		scanf ("%d", &nb1);
    
		printf ("Veuillez entrer un chiffre entre 0 et 7 \n");
   
		scanf ("%d", &nb2);
	}
   while(nb2<0 || nb2>7 && nb2==nb1)
	{
		printf("Cet entier n'est pas compris entre 0 et 7 \n");
    	scanf ("%d", &nb2);
    
    	printf ("Veuillez entrer un chiffre entre 0 et 7 \n");
   
		scanf ("%d", &nb3);
	}
   while(nb3<0 || nb3>7 && nb3==nb1 && nb3==nb1)
	{
		printf("Cet entier n'est pas compris entre 0 et 7 \n");
    	scanf ("%d", &nb3);
    
    	printf ("Veuillez entrer un chiffre entre 0 et 7 \n");
   
		scanf ("%d", &nb4);
	}
   while(nb4<0 || nb4>7 && nb4==nb1 && nb4==nb2 && nb4==nb3)
	{
		printf("Cet entier n'est pas compris entre 0 et 7 \n");
    	scanf ("%d", &nb4); 
	}
}

// Fonction verifiant si le joueur a trouve la bonne combinaison
// Retourne 0 si la combinaison est fausse, 1 si elle est correcte
int verif()
{ 
	if (face1 == couleur1) {printf ("1");}
	else if (face1 == couleur2 || face1 == couleur3 || face1 == couleur4 || face1 == couleur5 || face1 == couleur6) {printf ("0");}
	if (face2 == couleur2) {printf ("1");}
	else if (face2 == couleur1 || face2 == couleur3 || face2 == couleur4 || face2 == couleur5 || face2 == couleur6) {printf ("0");}
	if (face3 == couleur3) {printf ("1");}
	else if (face3 == couleur1 || face3 == couleur2 || face3 == couleur4 || face3 == couleur5 || face3 == couleur6) {printf ("0");}
	if (face4 == couleur4) {printf ("1");}
	else if (face4 == couleur1 || face4 == couleur2 || face4 == couleur3 || face4 == couleur5 || face4 == couleur6) {printf ("0");}
	if (face5 == couleur5) {printf ("1");}
	else if (face5 == couleur1 || face5 == couleur2 || face5 == couleur3 || face5 == couleur4 || face5 == couleur6) {printf ("0");}
	if (face6 == couleur6) {printf ("1");}
	else if (face6 == couleur1 || face6 == couleur2 || face6 == couleur3 || face6 == couleur4 || face6 == couleur5) {printf ("0");}
 
	if (face1 == couleur1 && face2 == couleur2 && face3 == couleur3 && face4 == couleur4 && face5 == couleur5 && face6 == couleur6) {
		printf ("Gagne!!!");
	return (1);}
	else  { return (0);}
	// Si toutes les faces sont correctes, affiche gagne
}

// Retourne la valeur choisie en demandant au joueur s'il souhaite :
// - 0 quitter
// - 1 continuer
// - 2 voir les regles
int continuer()
{ 
	printf (" Voulez vous quitter - 0 \n Continuer - 1  \n Voir les regles - 2 \n");
	scanf ("%d");
}

// Programme principal
int main()
{  
	int choix = 0;	// Pour le choix du joueur
	int end = 1;    // 1 si le joueur a gagne
	
		// Affiche les regles du jeu et demande au joueur s'il veut commencer (tape 1) ou quitter (tape 0)
	regles();
	choix = continuer();
	printf ("%d",continuer());
	scanf("%d",&choix);
	
	srand(time(NULL));  // Pour l'aleatoire (necessaire pour le melange)
	
	// Tant que le joueur ne choisi pas de quitter le jeu
	while(choix != 1)
	{   
		continuer ();
		init();	 // Initialise le jeu
	}
		while( end != 1 )
		{    
			cpt = cpt+1;
			
			jouer();		// Le joueur entre sa combinaison
			end = verif();	// Verifie si la combinaison est la bonne			
		}
		
		// Demande au joueur s'il souhaite continuer, voir les regles ou quitter le jeu
			choix = continuer();
	}
	/** Fin du jeu **/
	
	return 0;
}

