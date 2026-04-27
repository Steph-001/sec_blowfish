---
title: "Clifi"
date: 2026-04-25T09:51:59+02:00
draft: false
weight: 5
showTableOfContents: true   # TOC à droite sur desktop (caché sur mobile)
# taught: YYYY-MM-DD    # ISO date — affiche "May 2026" sur la home
featureimage: "bear.jpg"        # nom du fichier image dans ce dossier (ex: "cover.jpg")
description: "Can cli-fi save the world?"         # problématique du chapitre (s'affiche en gros sous le titre)
lexicon:
  # - term: "word"
  #   definition: "sa définition"
  #   stressed: "w*ord"   # l'astérisque précède la voyelle accentuée
---

<!--
  Structure recommandée d'un chapitre (modèle aboriginals — voir CLAUDE-NOTES.md) :

    ## A - Titre de section          ← h2, JAMAIS h3
    {{< fullscreen-image src="img1.jpg" >}}

    ## B - Titre de section
    {{< pdf src="doc.pdf" max_width="100%" >}}

  Shortcodes utiles (tous en defaults — pas besoin de max_width/align) :

    Image avec option fullscreen :
      {{< fullscreen-image src="cover.jpg" >}}

    Image avec card-caption :
      {{< fullscreen-image src="cover.jpg" >}}
      <div class="card">
        <div class="card-body">
          <p class="card-text text-justify">Légende.</p>
        </div>
      </div>

    Vidéo (toujours dans un wrapper, à 100%) :
      <div class="video-plus-card-wrapper mb-4" style="max-width:100%;">
      {{< local-video src="X.mp4" poster="X.png" max_width="100%" align="left">}}
      <div class="card">
        <div class="card-body">
          <p class="card-text text-justify">Légende vidéo.</p>
        </div>
      </div>
      </div>

    PDF (rasterisé en images empilées + bouton Download) :
      {{< pdf src="doc.pdf" max_width="100%" >}}

      ⚠️ Penser à lancer `python3 ~/Sync/scripts/convert_pdfs.py ~/Sync/sec`
      après avoir ajouté un PDF, pour générer les images empilées.

    Audio :
      {{< audio src="X.mp3" width="100%" rounded="true" >}}

    Spacer (uniquement entre 2 médias sans heading entre eux) :
      {{< spacer height="1rem" >}}

  Place tous les médias (images, pdf, mp3, mp4) dans CE dossier.
-->
