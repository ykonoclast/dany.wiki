Roadmap prévisionnelle :

* un script en python capable de lire un fichier texte contenant une liste d'ordres pour diplomacy et optionnellemment un fichier JSON contenant la liste des provinces et si elles sont actuellement occupées ou pas
Répond dans la console les positions finales des unités en fonction de si les ordres sont valides (dans la forme, l'applicabilité au unités indiquées et si la province existe) et de si ils passent (soutien non coupé etc.).

* gestion des instances : on va interroger un autre script (vraisemblablement) qui lui va gérer via des tokens de parties des instances de celles-ci et stocker les infos dans une base SQLite.

* gestion des ajustements : on va enrichir le modèle avec les données de l'état de la partie : la saison, l'année, le nombre de centres de chaque joueur (il attribue donc une nationalité aux différentes unités). Le système sait initialiser une partie (avec les unités de base, dans le fichier JSON contenant la liste des provinces) et sait au début combien il y a de joueurs et quelles puissances ils jouent, il se souvient de ceci et ne finit un tour (en appelant le script initial de décodage) que lorsque tous les ordres sont rendus (sauf mécanisme d'override par le temps de rendu des ordres et le désordre civil). Le système fait tenir les unités qui n'ont pas reçu d'ordre.
Tous les résultats sont inscrits en texte et ensuite dans un fichier JSON avec la liste des positions des unités, les ordres invalidés par puissance, les ajustements, la chrono du tour (saison, année) le nombre de centres etc.

* le système est positionné dans un serveur capable de recevoir les infos par simple texte (de la forme pays: et liste des ordres, un par ligne). Il peut être ensuite interrogé pour répondre le JSON de résultat.

* le système peut recevoir des mails et y répondre (mails avec des ordres et mails interrogeant sur l'état de la session, il répond automatiquement quand un tour est échu avec les infos précédentes)

* le système peut recevoir des ordres d'ajustements en automne.

* l'ensemble est déployé dans un package (RPM et DEB) avec la dépendance python3 et sqlite3

* (projet externe) une appli android qui accède au serveur et guide dans la rédaction des ordres en fonction de l'état de la session. En persistance elle ne gère que le token de la partie et la recharge quand elle est lancée en appelant le serveur. Elle bloque la rédaction es ordres quand ceux d'un tour ont déjà été envoyés et que le tour n'est pas achevé.

* (projet externe) une interface par JSF/JSP ou autre est mise en place et une petite servlet interroge le système python derrière.
