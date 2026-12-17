---
layout: post
title: Utiliser votre shell comme un chef
date: 2026-09-18 16:00:00 +0200
categories: cli quotidien ihm
wip: true
---

Vous venez de télécharger une archive compressée depuis votre terminal et vous vous apprêtez à la décompresser. Mais au moment de taper la commande, c’est le trou de mémoire : impossible de vous rappeler les bonnes options ! Résultat, vous passez 10 minutes à chercher sur Internet une commande que vous auriez pu retrouver en seulement 10 secondes grâce à ces quelques astuces.


## Avant-propos 

[Pas le temps ? Passez directement aux astuces](#mes-astuces) 

En 1971, le premier shell nommé Unix Thompson shell a été introduit par Ken Thompson<sup>[1](#références)</sup>. A cette période il n'y avait pas internet et la seule manière d'accéder a la documentation était depuis un manuel imprimé. L'année d'après apparait l'utilitaire man avec la version 2 d'Unix

Aujourd’hui, la plupart des systèmes disposent d’un shell et, avec l’essor de l’open source, les outils comme les ressources ne manquent pas. Mais avons-nous adopter les bonnes habitudes ? 

Ces astuces reposent sur l’idée qu’utiliser un shell efficacement, c’est avant tout savoir construire ses commandes avec fluidité, tout en comprenant ce que l’on fait.

## Mes astuces 

### 1. Exploiter les cheatsheets


Un excellent outil pour découvrir rapidement les usages courants d'une commande est [tldr](https://github.com/tldr-pages/tldr). Il fournit, en quelques secondes, des exemples concrets et directement réutilisables sans avoir à parcourir de longues pages de documentation. 

Pour mettre en pratique cette astuce [téléchargez l'outil](https://github.com/tldr-pages/tldr#how-do-i-use-it) et essayez de lancer `tldr tar`.

Des outils similaires existent tel que cheat.sh, devhints, eg etc<sup>[2](#références)</sup>. 

<div class="container">
  <div class="row justify-content-center align-items-start g-4 p-3">

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="/assets/images/articles/2026-09-21-commande-shell/tldr.gif"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="tldr"
        >
        <span class="text-center mt-2">tldr</span>
      </div>
    </div>

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="https://raw.githubusercontent.com/srsudar/eg/refs/heads/master/eg-demo.gif"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="eg"
        >
        <span class="text-center mt-2">eg</span>
      </div>
    </div>

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="/assets/images/articles/2026-09-21-commande-shell/navi.gif"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="navi"
        >
        <span class="text-center mt-2">navi</span>
      </div>
    </div>

  </div>
</div>

### 2. Outils interactifs

Plusieurs outils interactifs existent pour simplifier d'autres beaucoup plus complexes tels que [lazydocker](https://github.com/jesseduffield/lazydocker), [lazygit](https://github.com/jesseduffield/lazygit), [btop](https://github.com/aristocratos/btop), [k9s](https://github.com/derailed/k9s) etc...


<div class="container">
  <div class="row justify-content-center align-items-start g-4 p-3">

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="https://github.com/jesseduffield/lazydocker/raw/master/docs/resources/demo3.gif"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="lazydocker"
        >
        <span class="text-center mt-2">lazydocker</span>
      </div>
    </div>

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="https://github.com/derailed/k9s/raw/master/assets/screen_dp.png"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="k9s"
        >
        <span class="text-center mt-2">k9s</span>
      </div>
    </div>

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="https://raw.githubusercontent.com/aristocratos/btop/refs/heads/main/Img/normal.png"
          class="img-fluid"
          style="width: 400px; max-width: 100%; height: auto;"
          alt="btop"
        >
        <span class="text-center mt-2">btop</span>
      </div>
    </div>

  </div>
</div>


### 3. Exploiter le manuel pour comprendre en profondeur le fonctionnement de vos commandes 

- `man` permet d'accéder a la documentation complète d'une commande, syscall, fichiers spéciaux format de fichier directement depuis votre shell.
- `whatis` permet d'obtenir seulement la courte description d'une commande donnée

La plupart des commandes possède aussi une option `--help` afin d'explorer les arguments et le fonctionnement.


### 4. Utiliser les raccourcis-clavier

Il existe de nombreux raccourcis clavier pour aller plus vite. Ils sont disponible [ici](https://fr.linux-terminal.com/?p=5176)

En voici quelques-uns :

<div class="d-flex flex-wrap justify-content-between">

  <div style="flex: 0 1 400px;">
    <table>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">A</span></td><td>Aller au début de la ligne</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">E</span></td><td>Aller à la fin de la ligne</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Alt</span> + <span class="border border-white rounded px-2 py-1">B</span></td><td>Reculer d'un mot</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Alt</span> + <span class="border border-white rounded px-2 py-1">F</span></td><td>Avancer d'un mot</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">U</span></td><td>Supprimer jusqu'au début</td></tr>
    </table>
  </div>

  <div style="flex: 0 1 400px;">
    <table>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">K</span></td><td>Supprimer jusqu'à la fin</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">W</span></td><td>Supprimer le mot précédent</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">Y</span></td><td>Restaurer le texte supprimé</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">R</span></td><td>Rechercher dans l'historique</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Alt</span> + <span class="border border-white rounded px-2 py-1">.</span></td><td>Récupérer le dernier argument</td></tr>
    </table>
  </div>

  <div style="flex: 0 1 400px;">
    <table>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">C</span></td><td>Annuler</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">Z</span></td><td>Suspendre</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Tab</span></td><td>Autocompléter une commande</td></tr>
      <tr><td><span class="border border-white rounded px-2 py-1">Ctrl</span> + <span class="border border-white rounded px-2 py-1">L</span></td><td>Effacer l'écran</td></tr>
      <tr><td>!!</td><td>Réexécuter</td></tr>
    </table>
  </div>

</div>

### 5. Retrouver les commandes oubliés

La commande `apropos` permet de retrouver une commande oubliée avec les courtes descriptions fournies par leur manuel. Un exemple immédiat serait le mot clé "manuel" pour trouver la commande `man`.

<div class="container">
  <div class="row justify-content-center align-items-start g-4 p-3">

    <div class="col-auto">
      <div class="d-flex flex-column align-items-center">
        <img
          src="/assets/images/articles/2026-09-21-commande-shell/apropos.gif"
          class="img-fluid"
          style="width: 600px; max-width: 100%; height: auto;"
          alt="lazydocker"
        >
      </div>
    </div>
  </div>
</div>

### 6. Outil d'auto complétion et proposition de correction 

Avec zsh, vous pouvez installer des thèmes et extensions. L'une d'entre elle est [zsh-autosuggestion](https://github.com/zsh-users/zsh-autosuggestions) qui vous affiche des suggestions et informations sur la commande que vous êtes en train d'écrire tel que vous proposer une commande déjà écrite ou des explications sur les arguments possible pour une commande donnée.


Il existe de nombreuses autres extensions qui peuvent vous faciliter la vie. N'hésistez a a y jeter un coup d'oeil  


<div class="container">
  <div class="row justify-content-center g-4 p-3">

    <div class="col-12 col-lg-6">
      <div class="ratio ratio-16x9">
        <iframe
          src="https://www.youtube.com/embed/wHnMd8uz6j0"
          title="Utilisateur expérimenté"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>
    </div>
  </div>
</div>

### 7. Exploiter l'historique 

Si vous voulez faire une commande que vous avez déjà faites vous pouvez utiliser `CTRL + R` et utiliser les flèches pour sélectionner la commande. 
La commande `history` permet aussi d'explorer l'historique des commandes exécutées



### 8. Les alias 

Si il y a des commandes que vous faites tout le temps vous pouvez crée des alias. Exemple avec kubectl : alias k="kubectl" 




## Références 

1. [Thompson shell](https://en.wikipedia.org/wiki/Thompson_shell)
2. [Projet similaire a tldr-page](https://github.com/tldr-pages/tldr#similar-projects)
