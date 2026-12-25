# FurCommissions

FurCommissions suit des commandes personnalisées (dessins, accessoires de fursuit) sur un PC Windows et, si vous le voulez, affiche leur avancement sur un tableau Trello public.

![Liste des commandes par état](captures/commandes.png)

*D'un coup d'œil : ce qui est en cours, ce qui attend, ce qui reste à payer.*

## Ce que fait le programme

- Une fiche par commande : pseudo, catégorie, description, prix, date prévue, contact et notes.
- Des états, de la demande à la livraison, et une file d'attente à réordonner.
- Les versements et le reste à payer. Une erreur se corrige par une écriture inverse, rien n'est effacé.
- Un message d'état à copier pour prévenir le client.
- Des sauvegardes (dont une à chaque fermeture, les vingt dernières sont gardées) et un export CSV.

Il ne fait ni facture ni encaissement : il note ce que vous avez reçu.

![Fiche d'une commande](captures/fiche.png)

*La fiche d'une commande et son avancement.*

![Versements, carte Trello et message au client](captures/versements.png)

*Les versements reçus et le message à envoyer au client.*

## Tableau Trello (facultatif)

La publication est désactivée tant que vous ne l'activez pas. Seuls le numéro de commande et le pseudo sont publiés, et vous pouvez masquer le pseudo d'une commande. Le contact, les notes et les montants restent sur le PC.

Il faut un compte Trello. Vous choisissez un tableau (ou en créez un), la colonne de chaque état, puis vous vérifiez ce qui sera visible avant d'activer.

## Installation

Il faut Windows 10 ou 11 en 64 bits. L'affichage utilise Microsoft Edge WebView2, présent d'origine sur Windows 11.

- Depuis la page **Releases** de ce dépôt : téléchargez l'installeur et lancez-le.
- Ou depuis **Fur Suite**, qui installe et met à jour les programmes Fur.

Vos données sont dans `%APPDATA%\FurCommissions`.

### Version portable

Copiez `FurCommissions.exe` dans `<dossier>\FurCommissions\` et créez à côté un fichier vide `portable.txt`. Les données vont alors dans `<dossier>\donnees\FurCommissions`. La connexion à Trello suit le dossier, chiffrée par un code PIN demandé à chaque ouverture. La base des commandes, elle, n'est pas chiffrée : gardez le dossier en lieu sûr.

Les captures montrent des données inventées.
