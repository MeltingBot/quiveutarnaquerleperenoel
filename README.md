<p align="center">
  <img src="logo.webp" alt="Qui veut arnaquer le Père Noël ?" width="480">
</p>

# Qui veut arnaquer le Père Noël ?

Le challenge de Noël [ZeroNeurone](https://github.com/MeltingBot/zeroneurone).

Cette année, le Pôle Nord a reçu 12 000 lettres avant la clôture du tri, le 30 novembre. Le lutin chargé du tri en a mis une de côté, la lettre **PN-10729**, parce qu'aucun enfant de ce nom n'habite à l'adresse indiquée. Il en est certain, son auteur a écrit plusieurs fois au Père Noël sous de faux noms. Le Père Noël veut le démasquer avant le 24 décembre et vous confie le sac.

## Votre mission

Retrouvez la seule lettre que le tricheur a signée de son vrai nom, avec sa vraie adresse. Le flag est son numéro suivi du secret qu'il y a glissé, au format :

```
PN-00000-SECRET
```

## Le matériel

Le fichier [`Qui veut arnaquer le Père Noël.zip`](Qui%20veut%20arnaquer%20le%20P%C3%A8re%20No%C3%ABl.zip) s'importe dans ZeroNeurone. Chaque lettre y est un élément, avec ses propriétés et son texte intégral. Le centre de tri a numérisé une partie des enveloppes et certains dessins, qui sont joints aux lettres.

Toutes les identités sont fictives, et tout ce qu'il faut savoir se trouve dans l'archive.

## Démarrer

1. **Ouvrir [zeroneurone.com](https://zeroneurone.com).** Rien à installer : l'application tourne dans votre navigateur, et vos données restent sur votre machine.

2. **Importer le sac.** Depuis la page d'accueil, importez le ZIP. Il contient 12 000 lettres et près de 5 000 images : laissez-lui quelques instants.

3. **Ouvrir la lettre PN-10729** (`Ctrl+K`, puis tapez son numéro) et tirez le fil.

## Ce qui peut vous aider

12 000 lettres, c'est trop pour tout lire. ZeroNeurone est fait pour ça :

- **Recherche plein texte** (`Ctrl+K`) dans les libellés, les propriétés et le texte des lettres.
- **ZNQuery**, pour croiser des critères : `tag = "..." AND ...`, avec un constructeur visuel si vous n'aimez pas taper les requêtes.
- **La Matrice**, une vue tableau triable et filtrable de toutes les lettres.
- **La Timeline** et **la Carte**, pour voir quand et d'où les lettres sont parties.
- **Les Suggestions de liens**, qui proposent les rapprochements (valeurs communes, lieux proches…). Vous acceptez ou vous écartez.
- **Les onglets**, pour isoler vos suspects sans perdre le reste du sac.
- **Le rapport**, pour garder la trace de votre raisonnement avec des liens vers les lettres.

La [documentation utilisateur](https://doc.zeroneurone.com) détaille chacune de ces fonctions.

## Vérifier son flag

Ouvrez [la page de vérification](https://meltingbot.github.io/quiveutarnaquerleperenoel/verifier.html) dans votre navigateur et tapez votre flag. La vérification se fait sur votre machine : le flag n'est envoyé nulle part, et personne ne sait qui a joué ni qui a trouvé.

## Fair-play

Ne publiez pas le flag avant le 24 décembre, laissez les autres enquêteurs chercher. La solution complète sera ajoutée à ce dépôt après Noël.

Joyeux Noël, et bonne enquête 🎄
