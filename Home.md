Roadmap prévisionnelle :

* un script en python capable de lire un fichier texte contenant une liste d'ordres pour diplomacy et optionnellemment un fichier JSON contenant la liste des provinces plus un indiquant si elles sont actuellement occupées ou pas (ce dernier est un placeholder, il sera rapidement remplacé par une base de données).
Répond dans la console les positions finales des unités en fonction de si les ordres sont valides (dans la forme, l'applicabilité au unités indiquées et si la province existe) et de si ils passent (soutien non coupé etc.). On ne gère pas encore les clients séparément : on reçoit toutes les infos d'un tour.
+ ANTLR plutôt que bison/flex pour grammaire (version permissive?)

* gestion des instances : on va interroger un autre script (vraisemblablement) qui lui va gérer via des tokens de parties des instances de celles-ci et stocker les infos d'emplacement (au début de la passe de mise à jour et à l'issue) dans une base SQLite.

* gestion des ajustements : on va enrichir le modèle avec les données de l'état de la partie : la saison, l'année, le nombre de centres de chaque joueur (il attribue donc une nationalité aux différentes unités). Le système sait initialiser une partie (avec les unités de base, dans le fichier JSON contenant la liste des provinces) et sait au début combien il y a de joueurs et quelles puissances ils jouent, il se souvient de ceci et ne finit un tour (en appelant le script initial de décodage) que lorsque tous les ordres sont rendus (sauf mécanisme d'override par le temps de rendu des ordres et le désordre civil). Le système fait tenir les unités qui n'ont pas reçu d'ordre.
Tous les résultats sont sortis en texte (pour le futur système de mail) et ensuite dans un fichier JSON avec la liste des positions des unités, les ordres invalidés par puissance, les ajustements, la chrono du tour (saison, année) le nombre de centres etc.

* Gestion des joueurs : chacun peut envoyer ses infos à son tour. Quand ils ont tous répondu, le système update. Rendre le truc un peu souple : on défini au début qui sont les joueurs (les unités neutres du coup ne sont pas animées et l'on n'attend pas après eux).

* Gestion du timing : après un certain temps (paramétrable dans le début de la partie) on considère le désordre civil patent.

* le système est positionné dans un serveur capable de recevoir les infos par simple texte (de la forme pays: et liste des ordres, un par ligne). Il peut être ensuite interrogé pour répondre le texte de résultat. Le client est juste un truc perso pour test

* le système peut recevoir des mails et y répondre (mails avec des ordres et mails interrogeant sur l'état de la session, il répond automatiquement quand un tour est échu avec les infos précédentes)

* le système peut recevoir des ordres d'ajustements en automne.

* gérer le "commencement" d'une partie avec premier mail (ou texte) indiquant le pays désiré, le mail de retour (si voulu) un token de partie si on veut rejoindre un truc en cours et potentiellement les options de carte et de règles (au début tout à défaut).

* remplacer le système d'accès direct en mode texte par un échange de JSON (le client est toujours un truc de test annexe)

* l'ensemble est déployé dans un package (RPM et DEB) avec la dépendance python3 et sqlite3

* (projet externe) une appli android qui accède au serveur et guide dans la rédaction des ordres en fonction de l'état de la session. En persistance elle ne gère que le token de la partie et la recharge quand elle est lancée en appelant le serveur. Elle bloque la rédaction des ordres quand ceux d'un tour ont déjà été envoyés et que le tour n'est pas achevé. utilise l'interface JSON précédemment mise en place

* ajouter ce qui manque à l'aspect administratif : un joueur est l'hôte de partie et peut accepter ou refuser des joueurs après le début de celle-ci (option à la création : accès libre ou pas) ainsi que les trucs qui sembleront de bon aloi (réfléchir à la situation)

* ajouter ces options d'administration à l'appli 

* (projet externe) une interface par javafx ou autre est mise en place et un peu de code (servlet?) interroge le système python derrière en consultation, action (même périmètre qu'appli android) avec l'accès JSON et interface d'administration protégée par login et mot de passe (à régler à l'installation du serveur et voir si l'échange peut-être crypté, fournir un outil textuel pour modifier le login/mot de passe)
