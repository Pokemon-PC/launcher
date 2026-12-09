# Pokémon PC — Launcher

Le launcher installe, met à jour et lance les ports PC natifs des jeux Pokémon, et le
fan-game Pokémon Coalition. *English below.*

## Télécharger et installer

1. Ouvrez la [dernière version](https://github.com/Pokemon-PC/launcher/releases/latest).
2. Téléchargez **`Pokemon-PC-Launcher_<version>_x64-setup.exe`** (Windows 10/11, 64 bits).
3. Lancez-le **une seule fois** : l'antivirus peut l'analyser 10 à 20 secondes avant
   d'afficher la fenêtre. Ne recliquez pas, sinon plusieurs installations se gênent.
4. Pas besoin de droits administrateur : tout s'installe dans votre dossier utilisateur.

Ensuite, le launcher se met à jour tout seul : il télécharge la nouvelle version en
avance, se ferme, l'installe et se rouvre.

## « Windows a protégé votre ordinateur » / antivirus

Le launcher et les jeux ne sont pas encore **signés** (un certificat de signature est
payant). Windows et certains antivirus (AVG, Avast…) se méfient donc des fichiers
récents qu'ils ne connaissent pas encore. Ce n'est pas un virus : tout est publié sur
GitHub (organisation Pokemon-PC) et chaque fichier est vérifié par le launcher (signature
des mises à jour, empreinte SHA-256 des jeux).

- **Écran bleu de Windows (SmartScreen)** : cliquez sur **Informations complémentaires**,
  puis **Exécuter quand même**.
- **« Accès refusé » au lancement d'un jeu** : c'est l'antivirus qui le bloque. Ajoutez une
  exception pour le dossier des jeux :
  `%LOCALAPPDATA%\fr.pokemonpc.launcher\jeux`
  (dans AVG : Paramètres, rubrique **Exceptions**, **Ajouter une exception**). Le launcher
  affiche le chemin exact quand ça arrive.
- **Fichier mis en quarantaine** : restaurez-le depuis la quarantaine de l'antivirus,
  puis ajoutez l'exception ci-dessus.

Chaque fichier bloqué à tort est signalé à l'éditeur de l'antivirus (faux positif) pour
qu'il soit débloqué chez tout le monde.

## Ce qu'il vous faut

- Vos propres sauvegardes de cartouches (ROM) : le launcher n'en fournit aucune.
- Windows 10 ou 11, 64 bits. Linux et macOS : plus tard.

---

## English

1. Open the [latest release](https://github.com/Pokemon-PC/launcher/releases/latest) and
   download **`Pokemon-PC-Launcher_<version>_x64-setup.exe`** (Windows 10/11, 64-bit).
2. Run it **once**: your antivirus may scan it for 10–20 seconds before the window shows.
3. No administrator rights needed. Afterwards the launcher updates itself.

The launcher and games are **not code-signed yet**, so Windows and some antivirus tools
may distrust new files:

- **"Windows protected your PC"**: click **More info**, then **Run anyway**.
- **"Access denied" when starting a game**: your antivirus blocks it. Add an exception for
  `%LOCALAPPDATA%\fr.pokemonpc.launcher\jeux` (the launcher shows the exact path).
- **Quarantined file**: restore it from quarantine, then add the exception above.

You need your own cartridge dumps (ROMs); none are provided.
