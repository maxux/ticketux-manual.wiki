Certaines options ont un impacte sur le fonctionnement d'autres options sans vraiment être clairement expliqué sur la plateforme. A chaque mise à jour, les messages d'aides s'améliorent pour donner plus de précisions sur les effets des composants mais parfois c'est difficile de trouver le bon endroit pour clarifier les choses. Cette page regroupe des explications toujours bon à garder à l'esprit lors de vos changements pour un événement.

# Payouts
- Il n'y a pas de versement d'argent implicite en fin de promotion d'event ou autre moment
- Chaque retrait d'argent doit être fait via l'onglet « Payouts » d'un évenement
- Vous pouvez demander un retrait de la sommes que vous voulez (disponible) à n'importe quel moment de la vente, sans frais
- Chaque retrait peut être effectué sur un compte différent, avec un nom différent (en cas de multiple organisateurs par exemple)
- Une fois une demande de paiement reçu, le virement instantané est effectué dans la journée au maximum en principe (habituellement quelques minutes ou heures)

# Settings
- Si vous cochez la case demandant le consentement de l'acheteur pour utiliser son adresse email à des fins promotionnels, lors de la dernière étape avant le paiement, l'acheteur à la possibilité de cocher une case pour donner son consentement. Cette case **n'est pas cochée** automatiquement (c'est une pratique illégale) et cette case n'est pas obligatoire. Bien que sur la page 'Orders', vous puissiez voir le nom et l'adresse email de vos clients, sans leur consentements vous ne pouvez légalement pas utiliser ces informations. Pour récupérer la liste des clients qui ont donnés leur consentement, une option 'Export' est disponible sur la page 'Orders'.

# Visibility
- Un événement 'Online' est un événement dont les ventes sont autorisées (si la date de début est passée, sinon vous aurez un compte à rebours).
- Un événement 'Offline' n'est pas accessible, quelque soit l'adresse publique utilisé. L'événement apparaîtra comme inexistant.
- Un événement 'Public' sera listé sur la page d'accueil de Ticketux, un événement 'Private' ne sera pas listé et ne sera accessible que via le lien de l'évent.

# Tickets
- Un ticket public est visible et disponible à l'achat sur la page de vente principale de l'évenement
- Un ticket privé n'est ni visible ni accessible depuis la page public, pour faire un billet privé, vous pouvez:
  - Créer un 'Order' depuis la page 'Orders' et ajouter n'importe quel ticket manuellement
  - Créer un 'Token' depuis la page tickets, qui vous permet de créer une page de vente privée et uniquement accessible via le lien qui sera crée avec le Token. Vous pouvez choisir tous les tickets visibles depuis la gestion du Token, les tickets privés sont autorisés.
  - Passer par la fonction 'Quick Sale' qui permet de faire une vente rapide sans devoir entrer les informations de l'acheteur.
- Il n'est pas possible de spécifier une quantité de tickets inférieur a la quantité déjà vendue.
- Vous pouvez outre passer la limite en quantité en créant un 'Order' manuellement depuis la page 'Orders', en tant qu'organisateur vous n'avez pas de restriction à ce niveau.
- Il est fortement déconseillé de changer le prix d'un ticket qui a déjà eu des ventes, ça a tendance à créer une confusion pour les acheteurs et également pour vous quand la liste des Orders n'affiche pas le même prix pour un même billet plus tard. Si vous souhaitez changer le prix d'un billet, le plus cohérent pour tout le monde est de créer un nouveau ticket au nouveau prix et de passer le tickets avec l'ancien prix, soldout.
- Pour passer un ticket soldout, vous pouvez:
  - Soit changer la quantité d'un ticket et mettre le nombre de tickets vendus, de sorte à ne plus avoir de tickets libres.
  - Utiliser la fonction 'Waves' sur la page 'Tickets' et spécifier le ticket soldout depuis une date antérieur (cependant ceci n'affecte pas les ventes privées via un 'Token').
- Il est également déconseillé de passer un ticket de public à privé (pour le cacher par exemple), lors des checkins, les tickets public et privés sont comptabilisés séparément. Les tickets privés sont habituellement fait pour des Guests, votre Crew, des jeux concours, ... et sur la page 'Live', vous pouvez voir combien de tickets privés et public ont été scannés. Si vous les mélangez c'est moins pratique.
- Un ticket 'Hidden' est caché **partout** où il aurait été visible normalement (que ça soit en vente publique ou via Token).
- Vous pouvez modifier les tickets disponibles pour un 'Token' tant qu'aucune commande n'a été initié via de Token. Dès qu'une commande a été passé, la liste des tickets de ce Token est bloqué. Si vous devez changer la liste des tickets disponible, vous devez créer un nouveau Token et vous pouvez désactiver l'ancien Token.

De plus, il est important de savoir que:
- Lorsque quelqu'un tente de mettre en vente un ticket sur TicketSwap, il y a systématiquement une vérification auprès de Ticketux avant d'autoriser ou non la revente. Seul les tickets public uniques sont autorisés. Les tickets privés, les tickets groupé (multi) sont automatiquement refusé par il s'agit à priori d'un ticket Crew, Concours, Guest ou à tarif réduit groupé.
- La vérification du type de ticket se fait sur base du type actuel et non pas du type lors de la vente. Cela permet par exemple de bloquer la revente plus tard tard pour diverses raisons.

# Orders
- Un 'Order' est une commande, qu'elle soit publique, privée depuis un Token ou créer manuellement.
- Une fois qu'une vente en ligne est initiée, les tickets de cette commandes sont déjà générés et réservés pour cette commande. Les tickets ne sont cependant pas encore utilisables, ils le deviennent quand la commande est confirmée par la plateforme de paiement. Si l'acheteur n'a pas validé son paiement au bout de 30 minutes, la commande expire et les tickets sont supprimés (et donc de nouveau accessible pour une prochaine commande).

# Check-in
- Les utilisateurs qui n'ont que les droits 'Scanner' n'ont accès à rien d'autre que l'option Check-in.
- Le plus simple pour donner accès aux personnes qui doivent scanner les billets à la page de Check-in, c'est de créer un 'Quick Scan', il s'agit d'un qrcode donnant directement accès à la page de check-in pour cette personne uniquement.
- En cas de problème sur la page, vérifiez que vous avez la permission d'accéder à la/les caméras de votre appareil depuis le navigateur.
- Une fois que vous avez l'image de votre appareil photo à l'écran, vous devez simplement survoler le qrcode qui se trouve sur un ticket pour le scanner. Il est recommandé de zommer le PDF pour mieux voir le qrcode.
- La fonction de check-in a été pensée pour être rapide et efficace face à une forte affluence. Une fois qu'un qrcode a été trouvé, le bandeau supérieur devient soir vert (le ticket est valide), soit rouge (le ticket n'est pas valide). Si le bandeau est rouge, vous devez confirmer via le bouton, que vous avez bien vu que c'était refusé, vous avez un message vous expliquant pourquoi également.
- Dans le cas où vous n'avez pas vu la couleur du bandeau, si vous re-scanner le qrcode que vous venez de scanner, vous aurez un message vous rappelant que vous venez de scanner ce ticket et si le ticket était valide ou non. Naturellement si vous re-scanner un ticket que vous avez scanné précédemment (hormis le dernier), il apparaîtra comme invalide car déjà scanné.