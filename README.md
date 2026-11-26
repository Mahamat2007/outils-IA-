Le sujet : "le compteur de calories de snacks/le snack-o-meter"


L'idée : je crée un mini-site web où on choisit un snack (chocolat,chips...) dans un ménu déroulant et le site affiche ses informations nutritionnelles (calorie, sucre) avec 3 règles d'analyse :

1- Si le snack dépasse les 250 Kcal, afficher un avertissement

2- Si le taux de sucre est élevé, afficher un coseil 

3- Si c'est un fruit afficher "excellent choix"



Les idées de l'IA :

J'ai démandé à chat gpt d'approfondir mon idée de départ en créant 3 règles d'analyse combinant les calories (kcal) et le sucre (g)

règle 1 (vert) : Snack équilibré (<=150 kcal et <= 5 g de sucre)

règle 2 (Orange) : Snack modéré (entre 151 et 250 kcal, et entre 6 et 12g de sucre)

règle 3 (Rouge) : Snack très riche (> 250 kcal ou > 12 g de sucre)


Le code :
J'ai cherché l'API sur google et j'ai trouvé Open Food Facts, j'ai démandé l'idée de chat gpt à propos de cet API et sa cohérence avec mon site et il me l'a recommandé.

Chat gpt m'a proposé un simple code et j'ai mis en place et j'ai suivi ses instructions pour lancer le site;


Le site : D'après ma récherche, la requête "fetch" interroge l'API Open Food Facts en temps réel. Le léger délai observé est dû au temps de réponse du serveur qui est distant, ce qui explique aussi le bon fonctionnement d'une application web connectée.  
