<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# MediaVacuum

Application de bureau Windows qui enveloppe [yt-dlp](https://github.com/yt-dlp/yt-dlp) pour télécharger des vidéos, des playlists et des chaînes. Collez une URL, vérifiez la file avec les miniatures et les tailles, puis lancez le téléchargement avec une progression par élément. `yt-dlp.exe` et `ffmpeg` sont gérés par l'application au besoin.

![MediaVacuum](IMAGES/app_screen_v02.png)

## Fonctionnalités

- File d'abord : une URL est analysée avant tout téléchargement
- Playlists et chaînes avec progression et tailles par élément
- Préréglages vidéo et audio, sélecteur de format yt-dlp personnalisé
- Miniatures intégrées, noms de fichiers propres, thèmes clair et sombre
- Cinq langues : anglais, français, espagnol, allemand, russe
- Menu contextuel de l'Explorateur et mises à jour automatiques

## Prérequis

- Windows x64
- SDK .NET 9 pour compiler depuis les sources
- Un moteur JavaScript (Deno, Node, Bun ou QuickJS) pour YouTube ; Deno peut être téléchargé depuis les paramètres

## Installation

Téléchargez le dernier `MediaVacuum.exe` depuis les [Releases](https://github.com/frarthur/media-vacuum/releases/latest) et lancez-le. C'est un exécutable autonome unique, sans installateur.

Depuis les sources :

```powershell
dotnet run --project src/MediaVacuum
```

## Utilisation

1. Collez l'URL d'une vidéo, d'une playlist ou d'une chaîne et cliquez sur **Add to queue**.
2. Vérifiez la liste et décochez les éléments non souhaités.
3. Cliquez sur **Download**.

En ligne de commande :

```powershell
MediaVacuum.exe --install                 # ajouter le menu contextuel de l'Explorateur
MediaVacuum.exe --uninstall               # le retirer
MediaVacuum.exe --folder "C:\Media" --url "https://..."
```

`.\publish.ps1` produit l'exécutable monopage et son zip. Les réglages, journaux, binaires téléchargés et caches se trouvent dans `%LOCALAPPDATA%\MediaVacuum`.

## Licence

MIT
