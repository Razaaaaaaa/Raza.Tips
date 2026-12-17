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

En 1971, Ken Thompson introduit le premier shell Unix, le Thompson shell.<sup><a href="#références">1</a></sup> À cette époque, Internet n'existe pas encore et la documentation est principalement consultée à partir de manuels imprimés. Dès 1971, avec la première version d'Unix, apparaît également l'utilitaire man, qui permet d'accéder à la documentation directement depuis le terminal.

Aujourd'hui, la plupart des systèmes disposent d'un shell et, avec l'essor de l'open source, les outils et les ressources disponibles ne manquent pas.

Mais avons-nous réellement adopté les bonnes habitudes pour en tirer pleinement parti ?

Utiliser efficacement un shell ne consiste pas simplement à mémoriser des dizaines de commandes. C'est avant tout savoir retrouver les bonnes informations, construire ses commandes avec fluidité et comprendre ce que l'on exécute.

Voici quelques astuces et outils qui peuvent vous aider à gagner du temps au quotidien.
## Mes astuces 

### 1. Exploiter les cheatsheets


Inutile de parcourir une documentation complète chaque fois que vous avez oublié une option ou la syntaxe d'une commande.

Un excellent outil pour retrouver rapidement les usages courants d'une commande est tldr. Il propose des exemples concrets et directement réutilisables, sans avoir à parcourir de longues pages de documentation.

Pour mettre cette astuce en pratique, installez l'outil, puis essayez :

```sh
tldr tar
```
Vous obtiendrez une sélection d'exemples illustrant les utilisations les plus courantes de tar.

D'autres outils reposent sur le même principe, comme cheat.sh, Devhints ou encore eg.<sup>[2](#références)</sup>. 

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


Pour les outils relativement complexes comme Docker, Kubernetes ou Git, il existe des projets qui proposent des interfaces interactives directement dans le terminal. Ces interfaces permettent de simplifier certaines opérations en offrant une approche plus visuelle et intuitive, sans avoir à mémoriser toutes les commandes et leurs options.

C'est notamment le cas de :
- lazydocker : pour gérer ses conteneurs et environnements Docker.
- lazygit : pour manipuler ses dépôts Git.
- k9s : pour explorer et administrer des clusters Kubernetes.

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

Les cheatsheets sont pratiques pour retrouver rapidement une syntaxe, mais elles ne remplacent pas une documentation complète.

Lorsque vous souhaitez comprendre précisément le fonctionnement d'une commande, plusieurs outils sont à votre disposition :

`man` : permet d'accéder à la documentation détaillée d'une commande, d'un appel système, d'un fichier de configuration ou encore d'un format de fichier.
`whatis` : affiche une courte description d'une commande à partir de son entrée dans les pages de manuel.

`--help` : de nombreuses commandes proposent cette option pour afficher rapidement leur syntaxe et leurs principaux arguments.

Quelques exemples :
```sh
man tar
whatis tar
tar --help
```
Un conseil : prenez l'habitude de consulter le manuel lorsque vous découvrez une nouvelle commande. Vous comprendrez mieux son fonctionnement et éviterez certaines erreurs liées à une mauvaise utilisation de ses options.


### 4. Utiliser les raccourcis-clavier


Le terminal possède de nombreux raccourcis clavier qui permettent de manipuler une ligne de commande sans avoir à constamment utiliser la souris ou les flèches directionnelles.

La plupart de ces raccourcis sont fournis par GNU Readline et sont notamment disponibles dans Bash. Zsh propose également une grande partie de ces fonctionnalités.

Vous trouverez une liste plus complète [ici](https://fr.linux-terminal.com/?p=5176)

En voici quelques-uns particulièrement utiles :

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

Vous connaissez le rôle d'une commande, mais avez oublié son nom ? `apropos` permet de rechercher un mot-clé dans les descriptions des pages de manuel et d'afficher les commandes correspondantes.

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

Vous utilisez Bash ou Zsh au quotidien ? Il existe de nombreuses extensions permettant d'améliorer considérablement votre expérience dans le terminal.

Avec Zsh, par exemple, vous pouvez installer zsh-autosuggestions.

Cette extension affiche des suggestions directement pendant que vous saisissez une commande, en s'appuyant notamment sur votre historique. Vous pouvez ainsi retrouver et réutiliser facilement des commandes déjà exécutées.

D'autres extensions permettent d'améliorer l'autocomplétion, de mettre en évidence les erreurs de syntaxe ou encore de proposer des corrections.

N'hésitez pas à explorer les extensions disponibles : quelques ajouts bien choisis peuvent transformer votre expérience du terminal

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

Vous utilisez régulièrement les mêmes commandes ? Pourquoi ne pas leur attribuer un raccourci ?

Les alias permettent de créer des alternatives plus courtes à des commandes existantes.

Par exemple, si vous utilisez souvent Kubernetes, vous pouvez remplacer kubectl par k :

```
alias k="kubectl"
```

Vous pourrez ensuite utiliser :
```sh
k get pods
k get services
k describe pod mon-pod
```

Les alias sont particulièrement utiles pour les commandes longues ou répétitives.

Pour les conserver entre les sessions, ajoutez-les dans le fichier de configuration de votre shell, par exemple ~/.bashrc pour Bash ou ~/.zshrc pour Zsh.




## Références 

1. [Thompson shell](https://en.wikipedia.org/wiki/Thompson_shell)
2. [Projet similaire a tldr-page](https://github.com/tldr-pages/tldr#similar-projects)
