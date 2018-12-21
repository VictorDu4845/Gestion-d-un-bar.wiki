Bienvenue sur la page Wiki de mon projet d'application Java <strong>"Gestion d'un bar"</strong>.

<h2>Présentation<\h2>

Mon Projet Java est une petite application permettant de faire les comptes des clients d’un bar en fonction de leurs boissons consommées.

En effet, il est possible dans cette application via l’Interface Principale de « créer » des Clients en les assignant à une table mais aussi de « supprimer » ceux-ci de leurs tables respectives.

Une seconde Interface permet d’ajouter des boissons à la carte (initialement vide) en leur assignant un nom, prix et emplacement dans cette même carte. (Il y a aussi un champ TVA dont la valeur aurait pu servir, par exemple, à afficher le compte d’un client avec ou sans TVA mais ce genre d’idée a perdu de l’intérêt au fur et à mesure de l’avancement du Projet)

Enfin, en cliquant sur le nom du Client, on accède à une troisième interface permettant de faire le compte de ce Client en ajoutant/retirant des consommations provenant de la carte des boissons précédemment modifiée. Un « Ticket de Caisse » est automatiquement affiché à chaque ajout/retrait de consommation.

Enfin, un petit Chat est aussi présent dans cette Application, permettant à un employé du bar (qui prend les commandes et les apporte aux tables) de communiquer avec la Caisse (qui pourrait être vue comme un autre employé restant au comptoir). Ce genre de communication pourrait être utilisé, par exemple, pour demander à l’employé restant au comptoir de préparer des commandes que l’autre employé apportera aux différentes tables.

(Afin d’éviter une accusation de plagiat, je tiens à préciser que je n’ai pas entièrement « codé » seul cette dernière fonctionnalité, j’ai en effet trouvé en cherchant de la documentation sur les « Sockets » et « Threads » un code se rapportant plus ou moins à ce dont j’avais envie de réaliser et l’ai donc modifié/simplifié pour qu’il colle plus à mon Projet. Vous pouvez retrouver le code dont je me suis inspiré via ce [lien](https://stackoverflow.com/questions/42706914/multi-threaded-gui-java-socket-chat-application))

<h2>Les classes ne possédant pas d'interface graphique</h2>

<h3>Main.java</h3>
C'est la classe principale. Dans ce projet elle contient un constructeur de Interface_Graphique() afin d'afficher l'interface graphique principale mais si l'on veut "coder en console", c'est dans cette classe que l'on écrira les constructeurs et méthodes des classes n'ayant pas d'interface graphique.

<h3>Boisson.java</h3>
Cette classe contient un constructeur de boisson comprenant un nom, un prix dont un pourcentage de TVA et une quantité mais aussi des getters/setters pour chacune de ces données.

<h3>BoissonEtendue.java</h3>
Une version étendue de Boisson.java. À la base, elle devait contenir des méthodes supplémentaires telles que le taux d'alcool dans une boisson et afficher un message de prévention sur le ticket de caisse si un certain nombre de boissons alcoolisées avaient été commandées. N'étant pas si "nécéssaire" que ça, ce genre d'idée n'a finalement pas abouti durant l'avancement du Projet.

<h3>NomDuClient.java</h3>
Une classe permettant de créer un objet NomDuClient qui nous sera utile pour instancier directement un Node contenant le nom du client comme premier Node de son ticket de caisse.

<h3>TicketCaisse.java</h3>
Une classe permettant d'ajouter/retirer des boissons sur le ticket de caisse d'un client. Chaque sorte de boisson est représentée sous forme de Node dans la LinkedList. Une méthode afficher() retourne le "ticket de caisse complet", comprenant le nom du client, toutes ses consommations (si il y a plusieurs boissons comportant le même nom, c'est leur paramètre "quantité" qui est incrémenté)

<h2>Les classes possédant une interface graphique</h2>

<h3>Iterface_Chat_Caisse.java / Interface_Chat_Employe.java</h3>
L'interface de Chat. Un Employé peut communiquer avec la Caisse et vice-versa. Ces classe utilisent un Socket, un ServerSocket et des Threads.
(Comme dit plus haut, ces classes sont inspirées d'une publication sur StackOverflow )

<a href="https://imgur.com/VtPYqyw"><img src="https://i.imgur.com/VtPYqyw.png" title="source: Chat" /></a>

<h3>Interface_Graphique.java</h3>
L'interface principale de l'application, permettant d'assigner des clients à des tables en leur créant un ticket de caisse dont le premier Node comprend leur nom. C'est aussi via cette interface que l'on pourra accéder aux tables, à la liste des boissons mais aussi au chat.
<a href="https://imgur.com/2UGqVxT"><img src="https://i.imgur.com/2UGqVxT.png" title="Interface_Graphique" /></a>

<h3>ListeDeBoissons.java</h3>
La liste des boissons, chaque BoissonEtendue créée est liée à un numéro de 1 à 10 et peut-être ajoutée aux tickets de caisse des clients après avoir été instanciée dans cette interface.

<a href="https://imgur.com/ZCGucwc"><img src="https://i.imgur.com/ZCGucwc.png" title="ListeDeBoissons" /></a>

<h3>Table_1.java à Table_9.java</h3>
Ce sont les "tables" des clients, une interface permettant d'ajouter ou de retirer les boissons instanciées dans l'interface ListeDeBoissons aux tickets de caisse de ces clients.

<a href="https://imgur.com/SX46zHe"><img src="https://i.imgur.com/SX46zHe.png" title="Table" /></a>

<h2>Diagramme UML<\h2>

<a href="https://imgur.com/E70DmLj"><img src="https://i.imgur.com/E70DmLj.png" title="Diagramme UML" /></a>