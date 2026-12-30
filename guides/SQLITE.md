# Guide d'installation et d'utilisation de SQLite

Ce guide explique comment installer **SQLite en ligne de commande** sur
Ubuntu et Windows.
> SQLite ne nécessite pas de serveur à démarrer. La commande `sqlite3`
> ouvre directement un fichier de base de données avec une extension `.db` 

>[Documentation officielle](https://www.sqlite.org/cli.html).

------------------------------------------------------------------------

## 1. Ubuntu

### Étape 1 --- Installer SQLite

Ouvrez un terminal, puis exécutez :

``` bash
sudo apt update
sudo apt install sqlite3
```

### Étape 2 --- Vérifier l'installation

``` bash
sqlite3 --version
```

Une version de SQLite doit s'afficher.

------------------------------------------------------------------------

## 2. Windows

### Étape 1 --- Télécharger SQLite

1.  Ouvrez la [page officielle de téléchargement de SQLite](https://www.sqlite.org/download.html).
2.  Descendez jusqu'à la section **Precompiled Binaries for Windows**.
3.  Téléchargez l'archive **sqlite-tools-win-x64-3550000.zip**.

### Étape 2 --- Extraire les fichiers

1.  Créez un dossier pour extraire le ZIP dedans.
2.  Faites un clic droit sur l'archive ZIP téléchargée, puis choisissez **Extraire tout**.
3.  Choisissez le dossier que vous avez créé en **Étape 1**.

Vérifiez que le fichier suivant existe dans le dossier :

``` bash
sqlite3.exe
```

### Étape 3 --- Ajouter SQLite au PATH

Cette étape permet d'utiliser la commande `sqlite3` depuis n'importe quel dossier.

1. Ouvrez le menu **Démarrer** et recherchez **Modifier les variables d'environnement système**.

2. Cliquez sur **Variables d'environnement**.

3. Dans les **variables utilisateur**, sélectionnez **Path**, puis cliquez sur **Modifier**.

4. Cliquez sur **Nouveau** et ajoutez le chemin du dossier contenant `sqlite3.exe`.

5. Validez toutes les fenêtres avec OK.


### Étape 4 --- Vérifier l'installation

Dans un nouveau terminal, exécutez :

``` powershell
sqlite3 --version
```

Une version de SQLite doit s'afficher.

------------------------------------------------------------------------

## 3. Ouvrir ou créer une base de données `.db`

Une fois SQLite installé, la commande générale est :

``` bash
sqlite3 nom_de_la_base.db
```

Exemple :

``` bash
sqlite3 etudiants.db
```

Cette commande ouvre `etudiants.db` si le fichier existe dans le dossier. Sinon, elle crée une nouvelle base de données avec ce nom.

------------------------------------------------------------------------

## 4. Commandes utiles dans SQLite

Une fois dans l'invite `sqlite>`, vous pouvez utiliser les commandes
suivantes :

  -----------------------------------------------------------------------
  Commande                            Description
  ----------------------------------- -----------------------------------
  `.help`                             Affiche l'aide des commandes
                                      SQLite.

  `.databases`                        Affiche les bases actuellement
                                      ouvertes.

  `.tables`                           Affiche les tables de la base
                                      courante.

  `.schema`                           Affiche la structure des tables et
                                      des autres objets.

  `.read fichier.sql`                 Exécute les instructions SQL
                                      contenues dans un fichier.

  `.quit`                             Ferme SQLite et quitte l'invite.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Liens utiles

-   [Téléchargement officiel de SQLite](https://www.sqlite.org/download.html)
-   [Documentation officielle de la ligne de command SQLite](https://www.sqlite.org/cli.html)
