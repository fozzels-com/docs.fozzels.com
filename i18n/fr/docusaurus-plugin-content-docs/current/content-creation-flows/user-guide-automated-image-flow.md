---
id: '103000400446'
title: "4.5.1. Guide d'utilisation : Automated Image Flow"
sidebar_position: 14
slug: /content-creation-flows/user-guide-automated-image-flow
description: >-
  Créez des images de produit avec l'IA pour beaucoup de produits à la fois.
  Configurez un Image Flow en six étapes, testez-le sur de vrais produits,
  lancez-le et relisez chaque image avant son envoi vers votre boutique.
keywords:
- "flux d'images"
---

**Image Flow** crée des images de produit avec l'IA pour beaucoup de produits à la fois. Vous configurez un Flow une seule fois et vous le testez sur quelques vrais produits. Fozzels traite ensuite toute votre sélection. Les nouveaux produits qui remplissent plus tard vos conditions sont aussi inclus.

Vous configurez un nouvel Image Flow dans un assistant en six étapes :

1. **Store** : intégration, site web et vue de boutique
2. **What kind of image?** : type d'image, modèle d'IA et arrière-plan
3. **Products** : sélection, presets et photos produit
4. **Enrich the image** : style, images en plus, règles et prompt
5. **Test** : essayez le Flow sur de vrais produits
6. **Launch** : vérifiez et lancez

Le panneau de gauche montre toutes les étapes. Vous savez donc toujours où vous êtes et ce qui vient ensuite.

:::note
Rien ne part vers votre boutique sans votre accord. Chaque image attend d'abord votre validation.
:::

## Étape 1. Store

Allez dans **Image Flows** et cliquez sur **Create a new flow**. L'assistant s'ouvre.

Dans la première étape, vous choisissez à quoi les images sont destinées. Tout ce que vous configurez ensuite s'applique à cette combinaison.

1. Sélectionnez l'**Integration** : votre boutique ou votre PIM.
2. Sélectionnez le **Website**. Ce champ est disponible après la sélection d'une intégration.
3. Sélectionnez la **Store view (language)**. Ce champ est disponible après la sélection d'un site web.

![Étape 1, Store : les champs Integration, Website et Store view](/img/kb/content-creation-flows/user-guide-automated-image-flow/01-store.jpg)

Une barre de confirmation montre alors votre sélection et le nombre de produits dans cette vue de boutique. Par exemple : *Fozzels test website › Netherlands › fr · 16 products*.

![Étape 1, Store : la barre de confirmation avec la vue de boutique sélectionnée et le nombre de produits](/img/kb/content-creation-flows/user-guide-automated-image-flow/02-store-selected.jpg)

Cliquez sur **Next: what kind of image?** pour continuer. Le bouton est actif uniquement quand vous avez sélectionné l'intégration, le site web et la vue de boutique.

:::note
Votre boutique n'est pas dans la liste ? Connectez-la d'abord sous **Integrations**, puis ouvrez de nouveau l'assistant.
:::

## Étape 2. What kind of image?

Dans cette étape, vous décidez ce que Fozzels crée : le type d'image, le modèle d'IA, la taille et l'arrière-plan. En haut, vous voyez la vue de boutique de l'étape 1 et son nombre de produits.

:::tip
Utilisez un Brand Profile pour gagner du temps. Cliquez sur **Load brand profile** pour reprendre les réglages d'un profil enregistré : modèle, taille, arrière-plan, presets, style et règles. Cliquez sur **Save as brand profile** pour garder les réglages actuels pour vos prochains Flows.
:::

### Choisissez le type d'image

Chaque carte montre un exemple avant et après. Votre choix détermine les blocs que vous voyez à l'étape 4 et la taille que Fozzels propose.

- **Change background** : le produit reste le même. Seul l'arrière-plan change.
- **Packshot** : une image nette du produit, vu de face, sur un arrière-plan uni.
- **Lifestyle or mood** : le produit dans un décor qui convient à votre marque.
- **Packshot to AI model** : d'une photo à plat, d'un mannequin fantôme ou d'un packshot à un mannequin qui porte le produit.
- **Detail or close-up** : un gros plan sur le tissu, la fermeture, le logo ou la finition.
- **Colour variant** : la même image dans une autre couleur, tirée des attributs de votre produit.
- **Social or banner** : une image en portrait ou en largeur, avec de la place pour du texte.
- **Other** : décrivez vous-même ce que vous voulez, ou utilisez une photo d'exemple à l'étape 4.

![Étape 2 : les cartes avec les types d'image](/img/kb/content-creation-flows/user-guide-automated-image-flow/03-kinds-of-image.jpg)

### Choisissez le modèle d'IA

Le modèle détermine le niveau de détail, la fidélité des couleurs et le prix par image. Fozzels a déjà sélectionné l'option recommandée. Vous pouvez changer de modèle plus tard, sans configurer de nouveau votre Flow.

- **Fast and affordable** : convient aux arrière-plans et aux packshots en grand nombre.
- **Standard** (recommandé) : fiable pour les images de style de vie et d'ambiance. Il garde les logos et les étiquettes intacts.
- **Highest quality** : pour les images principales, les essayages et les gros plans où chaque détail compte. Jusqu'à 4K.
- **Your choice** : sélectionnez vous-même un fournisseur (OpenAI, xAI, Alibaba Cloud ou Google Gemini) et l'un de ses modèles.

Chaque carte montre le modèle, sa qualité et sa vitesse, son prix et le nombre d'images de référence qu'il accepte.

![Étape 2 : les cartes des modèles d'IA et la liste des fournisseurs](/img/kb/content-creation-flows/user-guide-automated-image-flow/04-ai-model.jpg)

### Choisissez la taille

Sous **Where will you use the image?**, sélectionnez **Product page**, **Product page, portrait**, **Social**, **Banner** ou **Other**. Fozzels règle alors un format et une résolution adaptés.

Vous pouvez aussi les sélectionner vous-même :

- **Aspect ratio** : formats carré, paysage ou portrait, comme 1:1, 4:3, 16:9 ou 3:4.
- **Resolution** : par exemple 1K ou 2K.

Les formats et les résolutions disponibles dépendent du modèle d'IA. À droite, **Preview** montre la forme, la résolution en pixels et la taille estimée du fichier.

### Choisissez l'arrière-plan

Activez **Which background?** pour donner la même couleur d'arrière-plan à chaque image.

- Sélectionnez une couleur standard, comme Pure white, Light grey ou Cream, ou sélectionnez un arrière-plan transparent.
- Pour utiliser votre propre couleur, cliquez sur le sélecteur de couleur.
- Pour ajouter une ombre douce sous le produit, cochez **Soft shadow**.

Quand l'arrière-plan est désactivé, il dépend du type d'image et de la scène que vous choisissez plus tard.

![Étape 2 : taille, arrière-plan et nom du Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/05-size-background-and-flow-name.jpg)

### Nommez votre Flow

Fozzels propose un nom à partir de vos choix, par exemple *My Packshot · Main Website · en_US*. Remplacez-le par un nom que vous reconnaîtrez dans votre liste de Flows. Pour retrouver le nom proposé, cliquez sur **Restore suggestion**.

Cliquez sur **Next: choose the products** pour continuer. Cliquez sur **Back** pour revenir à l'étape 1.

## Étape 3. Products

Dans cette étape, vous choisissez les produits qui reçoivent de nouvelles images. Vous choisissez aussi les presets et les photos produit que l'IA utilise.

### Which products?

Si vous n'ajoutez aucune condition, le Flow inclut tous les produits de la vue de boutique. Ajoutez des conditions pour réduire la sélection. Par exemple, sélectionnez une catégorie, une marque, une liste de SKU ou uniquement les produits avec un champ vide.

- **Add condition** : choisissez un champ, un opérateur (par exemple *is one of*) et une valeur.
- **Add condition group** : réunissez plusieurs conditions dans un groupe.
- **Filter set** : utilisez un ensemble de conditions enregistré.
- **All conditions / Any condition** : incluez un produit s'il remplit toutes les conditions, ou s'il en remplit au moins une.

Sous les conditions, vous voyez combien de produits correspondent. Par exemple : *A product is included if it meets all of the conditions. 1 product matches*.

![Étape 3 : les conditions et le bloc Browse products](/img/kb/content-creation-flows/user-guide-automated-image-flow/06-conditions-and-browse-products.jpg)

### Browse products (facultatif)

**Browse products** montre les produits qui remplissent vos conditions. Ici, vous pouvez :

- **Chercher** un produit par son nom.
- **Cocher des produits** pour les exclure, ou pour utiliser uniquement les produits cochés.
- **Sélectionner une autre photo source pour un produit.**

Pour sélectionner une autre photo source :

1. Cliquez sur la photo du produit. La fenêtre **Select image** montre toutes les photos de ce produit.
2. Sélectionnez les photos que l'IA doit utiliser.
3. Cliquez sur **Save**.

La fenêtre montre aussi combien de photos le modèle d'IA accepte par produit. Par exemple : *The flow's model takes up to 5 photos per product next to the presets*. Cette limite dépend du modèle d'IA que vous avez choisi à l'étape 2.

![La fenêtre Select image avec toutes les photos d'un produit](/img/kb/content-creation-flows/user-guide-automated-image-flow/07-select-image-per-product.png)

:::tip
Sélectionnez les photos produit par produit uniquement quand quelques produits ont besoin d'une autre photo. Pour beaucoup de produits à la fois, utilisez **Which product photos does the AI use?** ci-dessous.
:::

### Scene and model (à partir de vos presets)

Les presets gardent vos images cohérentes pour tous les produits. Cliquez sur **Add preset** et choisissez le type de preset :

- **Model** : une personne qui porte ou tient le produit.
- **Scene** : un décor ou un arrière-plan.
- **Product** : un autre produit à montrer à côté du vôtre.
- **Image** : une image de votre médiathèque, par exemple votre logo.
- **Generated Media** : une image que vous avez déjà créée avec Fozzels.

![Le menu Add preset avec les types de preset](/img/kb/content-creation-flows/user-guide-automated-image-flow/08-add-preset.png)

Sélectionnez un preset enregistré dans votre bibliothèque, ou créez-en un :

1. Saisissez un nom sous **Name**.
2. Sélectionnez le type sous **Kind** : ce que l'image montre, par exemple un mannequin, un arrière-plan ou une photo produit.
3. Téléversez le fichier sous **Media**.
4. Cliquez sur **Save**.

![La fenêtre New Image avec les champs Name, Kind et Media](/img/kb/content-creation-flows/user-guide-automated-image-flow/09-new-image-preset.png)

### Which product photos does the AI use?

L'IA utilise toujours la **photo principale**. Pour donner plus de détails à l'IA, ajoutez d'autres photos de la galerie du produit. Cliquez sur **Photo 2**, **Photo 3**, etc. Une photo sélectionnée a une coche bleue. Cliquez de nouveau sur la photo pour la retirer de la sélection.

Votre choix s'applique à **chaque produit du Flow**. Sous chaque position, vous voyez combien de produits ont une photo à cet endroit, par exemple *1 of 1 have this one*. Si un produit n'a pas de photo à cette position, Fozzels utilise ses autres photos sélectionnées.

![Les photos produit que l'IA utilise, avec les photos 2, 5 et 6 sélectionnées](/img/kb/content-creation-flows/user-guide-automated-image-flow/10-product-photos-the-ai-uses.png)

**Exemple :** votre Flow a 100 produits, et chaque galerie a le même ordre. La photo 2 est toujours la vue de face, la photo 3 le dos et la photo 4 un gros plan. Sélectionnez ces positions une seule fois, et l'IA utilise les mêmes vues pour les 100 produits.

:::note
Chaque modèle d'IA a son propre nombre maximal de photos par produit. Vos presets comptent dans ce maximum. Si un produit a trop de photos sélectionnées, Fozzels affiche un avertissement et ignore les dernières.
:::

Cliquez sur **Next: enrich the image** pour continuer.

## Étape 4. Enrich the image

Fozzels sait maintenant quel type d'image vous voulez et quelles photos produit utiliser. Dans cette étape, vous construisez votre prompt avec des blocs. Vous dites à l'IA ce qu'elle doit garder et à quoi l'image ressemble. Vous indiquez aussi si vous voulez plus d'images en une seule fois.

Chaque bloc a un interrupteur. Activez un bloc pour l'ajouter au prompt. Désactivez-le pour l'exclure. Tous les blocs sont facultatifs.

### What must be right

Le produit lui-même vient toujours de la photo source. Ici, vous choisissez ce que l'IA doit aussi respecter.

#### Attributes the image must match

L'IA reçoit ces champs du produit comme des faits. La couleur, la matière et la coupe correspondent ainsi à ce que vous vendez. Chaque produit reçoit ses propres valeurs.

- Fozzels propose des champs pour ce Flow, par exemple **Product Name**, **Categories** ou **Pattern**.
- Pour retirer un champ qui n'est pas utile pour l'image, cliquez sur **×**. Un prompt avec uniquement des champs utiles est plus clair pour l'IA.
- Pour ajouter d'autres champs du produit, cliquez sur **Add fields**.
- Le pourcentage sur chaque champ montre combien de produits sélectionnés ont une valeur dans ce champ.
- La ligne de couleur montre la même chose : bleu pour rempli, jaune pour rempli en partie et gris pour vide. Fozzels ignore un champ vide pour ce produit.

#### Details that must match

Cochez les détails que l'IA doit copier exactement de la photo source : la même forme, la même place, la même taille et le même texte. Les suggestions sont **Logo**, **Label**, **Print or pattern**, **Zip and buttons** et **Seams and stitching**.

![Étape 4 : les blocs What must be right avec les attributs et les détails](/img/kb/content-creation-flows/user-guide-automated-image-flow/11-what-must-be-right.jpg)

Pour ajouter un détail qui n'est pas dans la liste :

1. Cliquez sur **Add** sous les suggestions.
2. Décrivez le détail, par exemple *broderie sur la poitrine*.
3. Cliquez sur **Add**.

![La fenêtre Add your own detail](/img/kb/content-creation-flows/user-guide-automated-image-flow/12-add-your-own-detail.png)

### What the image looks like

Ces blocs définissent le style et la composition. Fozzels retient vos réglages pour vos prochains Flows.

#### Your brand style

Ce bloc définit la lumière, les couleurs et l'ambiance. Choisissez un style prêt à l'emploi : **Warm and natural**, **Clean and bright**, **Dark and moody**, **Soft pastel** ou **Editorial**. Vous pouvez aussi décrire le style avec vos propres mots, par exemple *lumière douce du matin, verts discrets*. Définissez-le une seule fois, et vos prochains Flows commencent avec ce style.

#### Position and space around the product

Ce bloc définit la place du produit dans l'image. Sans ce bloc, l'IA décide.

- **Centred, space around**
- **Fills the frame**
- **Left, space on the right for text**
- **Hero: low angle, large**

Activez **Exact space around the product** pour donner à chaque image la même marge de chaque côté :

- **5%** : peu d'espace blanc. Le produit remplit l'image. Convient aux petits produits.
- **10%** : une marge discrète. Convient à la plupart des boutiques.
- **15%** : plus d'air autour du produit. Convient aux produits avec beaucoup de détails.
- **20%** : beaucoup d'espace blanc. Convient aux boutiques de style de vie et aux produits de formes très différentes.

**Pourquoi c'est important :** l'IA crée chaque image un peu différemment. Fozzels mesure ensuite chaque image. La vue de face, la vue de dos et chaque produit ont ainsi la même taille dans votre boutique.

:::note
- Fozzels facture l'espace exact comme un redimensionnement.
- L'espace exact fonctionne uniquement avec une couleur d'arrière-plan unie de l'étape 2. Un arrière-plan en dégradé n'a pas de couleur unique à mesurer.
:::

![Les blocs What the image looks like avec le style de marque, la position et l'espace exact](/img/kb/content-creation-flows/user-guide-automated-image-flow/13-what-the-image-looks-like.jpg)

### More images from the same run

Par défaut, un Flow crée **une image par produit**. Avec ces blocs, il en crée plus : d'autres angles ou poses, et d'autres arrière-plans.

:::warning
Vérifiez le nombre d'images avant de continuer. Chaque angle, pose ou mise en situation en plus est une **image séparée**, et Fozzels facture chacune d'elles. Ce n'est **pas un collage** de plusieurs vues dans une seule image. Vous relisez et acceptez aussi chaque image séparément.
:::

#### Angles and poses

Montrez le même produit sous plus d'angles, ou le même mannequin avec la même tenue dans plus de poses :

- **Front** : de face, l'image de base
- **Back** : de dos, fonctionne aussi sans photo du dos
- **Side** : de profil, à gauche ou à droite
- **Three-quarter** : la face et le côté en même temps
- **From above** : vue de dessus, montre la forme
- **Close-up detail** : logo, fermeture, tissu
- **Open or unfolded** : ouvert ou déplié, si possible
- **Laid flat** : à plat sur une surface
- **Walking** : un mannequin en mouvement
- **Sitting** : un mannequin assis

**L'ordre des images est fixe.** Fozzels crée les images et les place dans votre boutique dans l'ordre des tuiles, de Front à Sitting. L'ordre dans lequel vous cochez les tuiles n'a pas d'importance. La première tuile cochée de la liste est l'image de base. Chaque autre tuile cochée est une image en plus dans le même style. Vos propres angles et poses viennent après ces tuiles.

![Les tuiles Angles and poses](/img/kb/content-creation-flows/user-guide-automated-image-flow/14-angles-and-poses.png)

:::note
Si aucune photo source ne montre le dos, l'IA le déduit de la face et des données du produit. Vérifiez bien ces images pendant le test.
:::

Pour ajouter votre propre angle ou pose :

1. Cliquez sur **Add your own angle or pose**.
2. Saisissez un nom sous **Name** : un texte court pour la tuile, de 60 caractères au maximum.
3. Remplissez **Description for the AI**, avec 200 caractères au maximum. Décrivez la pose, l'angle de vue et le décor. Par exemple : *le mannequin appuyé contre un mur, qui regarde par-dessus son épaule*.
4. Cliquez sur **Add**.

Votre propre angle ajoute une image par produit.

![La fenêtre Add your own angle or pose](/img/kb/content-creation-flows/user-guide-automated-image-flow/15-add-your-own-angle-or-pose.png)

#### Extra scenes

Ce bloc crée de nouveau la même image sur un autre arrière-plan. Chaque arrière-plan que vous sélectionnez est une image en plus.

- **Studio white** : net, pour les pages produit
- **Studio grey** : neutre, contraste plus doux
- **Lifestyle · living room** : un salon accueillant et chaleureux

Sous **Apply to**, choisissez **Only the first image** ou **All angles and poses**. La deuxième option multiplie le nombre d'images. Par exemple, 3 angles avec 2 mises en situation donnent 6 images en plus par produit, donc 9 images au total.

![Le bloc Extra scenes et le bloc Rules](/img/kb/content-creation-flows/user-guide-automated-image-flow/16-extra-scenes-and-rules.jpg)

:::note
Un Flow crée au maximum **10 images par produit**. Si vous sélectionnez plus d'angles et de mises en situation, Fozzels vous demande d'en sélectionner moins.
:::

### Rules

Fozzels vérifie chaque image avec ces règles avant son envoi vers votre boutique.

Les **Fozzels standard rules** sont activées pour chaque nouveau Flow :

- Produit, logo et étiquettes exactement comme sur la photo source
- Pas de texte, de filigrane ni de logo en plus
- Pas de produits ni de personnes en plus, sauf si vous le demandez
- La couleur et la matière suivent les données du produit
- Le produit entier dans l'image
- Réaliste : pas de mains déformées ni d'éléments qui flottent

Si une règle ne convient pas à vos images, décochez-la. Pour ajouter une règle, cliquez sur **Add your own rule** et saisissez-la, par exemple *toujours montrer le produit de face*.

### Images par produit

En bas de l'étape, vous voyez toutes les images que le Flow crée pour chaque produit. Par exemple, **Per product this flow makes 4 images** : Front, Back, Side et Close-up detail.

Fozzels crée chaque image séparément. Vous acceptez chaque image séparément, et elle reçoit sa propre place dans la boutique. Le texte à côté de chaque image montre sa place dans la galerie du produit. Les places viennent de vos réglages de l'étape 6 et de votre vue de boutique.

![La liste des images que le Flow crée par produit, avec leur place dans la galerie](/img/kb/content-creation-flows/user-guide-automated-image-flow/17-images-per-product.png)

### Your prompt

Tous les blocs que vous avez réglés se retrouvent dans l'éditeur **Prompt**. Chaque bloc est une partie séparée avec son propre nom, par exemple **Background**, **Brand style**, **Composition and crop**, **Angles and poses** et **Image rules**. Pour modifier les réglages d'un bloc, cliquez sur son icône d'engrenage. Pour retirer un bloc, cliquez sur **×**.

Sous les blocs, vous pouvez ajouter votre propre texte avec d'autres instructions pour l'IA. Fozzels remplace les mots entre doubles accolades par les données de chaque produit.

Près de l'éditeur, vous trouvez :

- **Attributes** : tous les champs produit de votre boutique. Triez-les (par exemple par *Most filled*) ou cherchez, puis ajoutez les champs dont vous avez besoin.
- **Snippets** : des morceaux de prompt enregistrés que vous pouvez réutiliser.
- **Preview** : le prompt avec les données d'un vrai produit.
- **Templates** : cliquez sur **Save as template** pour garder ce prompt pour d'autres Flows. Cliquez sur **Load** pour partir d'un prompt enregistré.

#### Écrivez-le vous-même ou demandez à l'AI Assistant

Vous pouvez écrire le prompt vous-même : saisissez vos instructions, ajoutez des attributs et insérez vos snippets. Vous contrôlez alors chaque mot.

Vous pouvez aussi demander à l'**AI Assistant**. Il connaît vos réglages des étapes précédentes : le Flow, les blocs de votre prompt, les règles, les angles et l'arrière-plan. Le texte qu'il écrit correspond à vos réglages. Une demande courte avec vos propres mots suffit, par exemple :

> *J'ai besoin d'un prompt général pour un packshot de jeans, sans mannequin. Tiens compte des poses et des règles qui sont déjà dans le prompt.*

L'assistant garde vos blocs tels quels et écrit le texte qui vient après. Choisissez ensuite l'un de ces boutons :

- **Add** : ajoutez le texte à la fin de votre prompt.
- **At cursor** : insérez le texte à l'endroit de votre curseur.
- **Replace all** : remplacez tout votre prompt par le texte.
- **Copy** : copiez le texte dans votre presse-papiers.

Sous **Notes**, l'assistant explique ce dont il a tenu compte, par exemple vos règles.

![L'éditeur de prompt avec l'AI Assistant](/img/kb/content-creation-flows/user-guide-automated-image-flow/18-prompt-editor-with-ai-assistant.jpg)

:::tip
Lisez le prompt avant de continuer. Vous voyez le résultat à l'étape suivante, quand vous testez le prompt sur de vrais produits.
:::

Cliquez sur **Next: test on real products** pour continuer.

## Étape 5. Test

Avant le lancement, testez votre Flow sur de vrais produits de votre sélection. Pour chaque produit, vous voyez la photo source à côté des nouvelles images, une pour chaque angle ou mise en situation. Vous connaissez donc le résultat avant que Fozzels traite tout votre catalogue.

### Choisissez les produits de test

Sous **Test products**, vous voyez les produits à tester. Les produits que vous avez déjà testés viennent en premier. Pour ajouter un autre produit, cherchez dans votre sélection par nom ou par SKU. Vous pouvez tester jusqu'à **10 produits**.

:::note
- **Un test coûte des tokens.** Quand Fozzels connaît le prix, il l'affiche, par exemple *Testing one product costs about €0.32*.
- **Vous gardez les images de test.** Fozzels ajoute chaque image de test à la liste des lots du Flow. Vous pouvez l'accepter et l'utiliser dans votre boutique. Vous ne payez donc pas deux fois pour le même produit.
:::

![Étape 5 : la liste des produits de test](/img/kb/content-creation-flows/user-guide-automated-image-flow/19-test-products.jpg)

### Lancez le test

- Pour tester un produit, cliquez sur **Test** à côté de lui.
- Pour tester tous les produits de la liste, cliquez sur **Test all**.
- Pour retirer un produit de la liste, cliquez sur **×**.

Pendant que Fozzels crée les images, chaque tuile affiche *Creating image…*. Chaque tuile porte le nom de son angle ou de sa pose, par exemple **Front**, **Back**, **Side** et **Close-up detail**. L'ordre est le même qu'à l'étape 4.

Un compteur en haut de la fenêtre montre votre progression, par exemple *1 of 1 tested*.

![Étape 5 : Fozzels crée les images de test](/img/kb/content-creation-flows/user-guide-automated-image-flow/20-creating-images.jpg)

### Vérifiez les résultats

Quand les images sont prêtes, comparez chacune avec la photo source.

![Les résultats du test : la photo source à côté des nouvelles images](/img/kb/content-creation-flows/user-guide-automated-image-flow/21-test-results.jpg)

Sous chaque image, vous trouvez trois boutons :

- **Create again** (flèche circulaire) : recréez cette image.
- **Approve** (✓) : l'image est bonne.
- **Reject** (✗) : l'image n'est pas bonne.

![Les boutons Create again, Approve et Reject sous une image](/img/kb/content-creation-flows/user-guide-automated-image-flow/23-test-image-buttons.png)

Pour recréer une image :

1. Cliquez sur la flèche circulaire sous l'image.
2. Décrivez ce qui doit changer, par exemple *moins d'ombre, le logo plus grand, une lumière plus chaude*. Pour utiliser le Flow tel qu'il est maintenant, laissez le champ vide.
3. Cliquez sur **Create again**.

Fozzels ajoute votre remarque au prompt de cette image uniquement.

![La fenêtre Create this image again](/img/kb/content-creation-flows/user-guide-automated-image-flow/22-create-this-image-again.png)

Pour tester de nouveau tout le produit, cliquez sur **Again**. Pour masquer ses images, cliquez sur **Collapse**.

:::tip
Une remarque est un moyen rapide d'améliorer une image. Si la même remarque aide pour plusieurs images, ajoutez-la au prompt à l'étape 4. Elle s'applique alors à chaque produit.
:::

### Regardez une image en détail

Cliquez sur une image pour l'ouvrir en grand. En haut, vous voyez l'angle et le produit, par exemple *Front · 5-pocket wide leg jeans | Cellma · 1 of 4*.

- **Image only / Next to the source photo** : voyez la nouvelle image seule, ou à côté de la photo source. Après avoir recréé une image, vous pouvez aussi la comparer avec la version précédente.
- **Flèches et miniatures** : passez aux autres images de ce produit.
- **Approve / Reject** : acceptez ou refusez l'image ici.
- **What should change? (optional)** et **Create again** : dites à l'IA ce qu'il faut changer et recréez l'image.
- **Prompt of [angle]** : le prompt exact que l'IA a reçu pour cette image, avec les données du produit. Pour modifier le prompt de tous les produits, allez à l'étape 4.

![La vue en grand d'une image avec les boutons et le prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/24-image-viewer.jpg)

:::tip
Une image est différente de ce que vous attendiez ? Lisez d'abord son prompt. Vous voyez exactement les instructions que l'IA a reçues.
:::

### Après le test

En bas, vous voyez un résumé, par exemple *1 of 1 products tested*.

- **Les images vous plaisent ?** Acceptez les images que vous voulez dans votre boutique, ou passez au lancement. Les images que vous n'avez pas acceptées attendent dans la relecture du Flow.
- **Les images ne vous plaisent pas ?** Revenez à l'**étape 4**, modifiez le prompt et testez de nouveau.

Cliquez sur **Next: launch** pour continuer. Pour lancer sans test, cliquez sur **Skip the test**. Nous vous recommandons de tester d'abord quelques produits, surtout si vous créez beaucoup d'images par produit.

## Étape 6. Launch

La dernière étape montre ce que votre Flow va faire. Vérifiez tout, décidez comment le Flow fonctionne et lancez-le. Vous pouvez modifier tous les réglages plus tard.

### Summary

Le bloc **Summary** montre vos choix des étapes précédentes :

- Le nom du Flow et la boutique
- Le type d'image et le nombre d'images par produit
- Les photos sources et les produits
- Les blocs et le modèle d'IA
- Le nombre d'images que vous avez testées

Pour modifier quelque chose, cliquez sur **change** à côté de la ligne. Vous allez directement à cette étape. Pour revoir vos images de test, cliquez sur **view** à côté de *Test*.

![Étape 6 : les blocs Summary et What will happen](/img/kb/content-creation-flows/user-guide-automated-image-flow/25-summary-and-what-will-happen.jpg)

### What will happen

À droite, Fozzels explique ce qui se passe après le lancement, par exemple :

1. À partir de la prochaine exécution, Fozzels traite 1 produit par jour, jusqu'à ce que tous les produits soient prêts.
2. Chaque image attend votre accord sur la page du Flow, avec la photo source à côté de la nouvelle image.
3. Les images acceptées vont dans la galerie, après vos propres photos.

En dessous, vous voyez une **estimation** du coût : le nombre d'images et le prix prévu. Si vous avez testé le Flow, le prix par image vient du coût de vos images de test. Fozzels affiche séparément les coûts en plus, comme l'espace exact autour du produit.

### How the flow runs

#### How many products per day?

Choisissez **10**, **25** ou **50 per day**, ou saisissez votre propre nombre. Fozzels montre combien de jours il lui faut pour tous les produits du Flow. Il ajoute automatiquement les nouveaux produits qui remplissent vos conditions.

:::tip
Choisissez un nombre que vous pouvez relire. Chaque produit reçoit toutes les images du Flow. Avec 4 images par produit et 25 produits par jour, vous avez 100 nouvelles images à relire par jour.
:::

#### Who approves the images?

Chaque image attend votre accord sur la page du Flow avant de partir vers votre boutique.

### Advanced settings

Ouvrez **Advanced settings (file name, size, roles, visibility, destinations)** pour plus de contrôle. Fozzels a déjà fait ces réglages. Vous en avez donc besoin uniquement pour des souhaits particuliers.

#### File name for pushed and downloaded images

Définissez le nom du fichier sans son extension. La valeur par défaut est `{name}_{generation_id}` :

- `{name}` : le nom du produit.
- `{generation_id}` : l'identifiant Fozzels de l'image.
- Le code d'un attribut, par exemple `{color}`. Sélectionnez un attribut sous **Add an attribute to the file name** pour l'insérer.

Vous pouvez utiliser des lettres, des chiffres, des espaces, `_` et `-`. Fozzels met le nom en minuscules et remplace les espaces par `-`.

:::note
Le nom d'une image envoyée vers votre boutique se termine toujours par `_{generation_id}`, car Fozzels reconnaît ainsi ses propres images. Dans les téléchargements ZIP, Fozzels utilise le nom tel quel. Les fichiers qui ont le même nom reçoivent `_01`, `_02`, etc.
:::

#### Destinations

Les destinations sont les endroits où vont les images acceptées : votre boutique, vos autres boutiques, des serveurs FTP, ou plusieurs à la fois. Votre boutique de l'étape 1 est activée par défaut. Pour ajouter une autre destination, cliquez sur **Add destination**.

![Les Advanced settings avec le nom du fichier, les destinations et la position de l'image](/img/kb/content-creation-flows/user-guide-automated-image-flow/26-advanced-settings.png)

:::note
Toutes les plateformes ne prennent pas en charge chaque option ci-dessous. Fozzels affiche uniquement les options que votre plateforme prend en charge.
:::

#### Image position in store

C'est la position des images dans la galerie du produit. Un nombre plus petit vient plus tôt : **1** est la première image (l'image principale). La valeur par défaut, **101**, place les images après celles que votre boutique gère elle-même.

Cette option fonctionne pour **Magento 2, Shopify, WooCommerce, VTEX, KatanaPIM et NextChapter**.

- Dans **Shopify**, vous choisissez une place : en premier, de 2 à 10, ou en dernier. Shopify a une seule galerie par produit. Vous ne pouvez donc pas définir la position par variante.
- Sur les autres plateformes, la plateforme décide où elle place les nouvelles images.

#### Image roles in store

Choisissez les rôles des images dans votre boutique, par exemple **Base**, **Thumbnail**, **Small** ou **Swatch**. Cette option fonctionne uniquement pour **Magento 2**.

#### Autres options

- **Hide pushed images on the product page** : Fozzels ajoute les images au produit, mais vos clients ne les voient pas. *Magento 2 uniquement.*
- **Also save the images as the default for all store views** : Fozzels enregistre les images pour tout le produit, et pas seulement pour la vue de boutique de ce Flow. *Magento 2 uniquement.*
- **Replace the source image instead of adding a new one** : la nouvelle image prend la place de la photo source. Fozzels **supprime alors la photo source de votre boutique**. *Magento 2 et NextChapter.* Voir les détails ci-dessous.
- **Process the product again when its source image changes** : quand la photo d'origine change dans votre boutique, Fozzels crée de nouvelles images pour ce produit. *Magento 2 et NextChapter.*

![La position de l'image, les rôles de l'image et les autres options](/img/kb/content-creation-flows/user-guide-automated-image-flow/27-position-roles-and-options.png)

#### Remplacez l'image source

Avec **Replace the source image instead of adding a new one**, la nouvelle image prend la place de la photo source :

- Dans **Magento 2**, elle reçoit la même position, le même libellé, les mêmes rôles et la même visibilité que la photo source.
- Dans **NextChapter**, elle reçoit la même position et les textes ALT de toutes les langues.

Vous pouvez utiliser cette option uniquement quand il est clair quelle photo la nouvelle image remplace. Le Flow doit utiliser **uniquement la photo principale** comme source et créer **une image par produit**. Dans tous les autres cas, Fozzels ajoute les nouvelles images.

:::warning
Faites une copie de vos photos d'origine avant d'utiliser cette option. Fozzels supprime de votre boutique la photo source remplacée.
:::

#### AI label in the file

Chaque image générée reçoit une mention « générée par l'IA » dans ses métadonnées, comme l'exige le règlement européen sur l'IA (AI Act).

- **Automatic (recommended)** : Fozzels sélectionne *Real photo edited with AI* quand il a créé l'image à partir d'une photo (produit, mannequin ou scène). Dans les autres cas, il sélectionne *Created by AI*.
- **Created by AI** ou **Real photo edited with AI** : Fozzels utilise toujours cette mention.

![La liste AI label in the file avec ses options](/img/kb/content-creation-flows/user-guide-automated-image-flow/28-ai-label-in-the-file.png)

#### Image size and format

Activez cette option pour donner une largeur et une hauteur exactes à chaque image générée. Vous pouvez aussi changer le format et la qualité. Fozzels facture cette option par image et affiche le prix à côté du titre. Il garde l'image d'origine.

1. Sélectionnez un réglage sous **Saved setting**, ou cliquez sur **New setting**.
2. Saisissez un nom pour le réglage.
3. Saisissez la largeur (**Width**) et la hauteur (**Height**) en pixels. Pour changer uniquement le format, cochez **Keep the original size**.
4. Pour remplir toute la taille et couper les bords qui dépassent, cochez **Crop to fill**. Sans cette option, l'image entière tient dans la taille.
5. Sélectionnez le **Format** (par exemple JPEG) et la qualité (**Quality**) en %.
6. Cliquez sur **Save setting**.

**Resize preview** montre le résultat : taille, échelle, recadrage et format. Pour modifier un réglage enregistré, cliquez sur **Edit**. Fozzels indique si d'autres Flows utilisent ce réglage.

:::note
Le format JPEG n'a pas de transparence. Les zones transparentes deviennent donc blanches.
:::

![Le bloc Image size and format avec un réglage enregistré](/img/kb/content-creation-flows/user-guide-automated-image-flow/29-image-size-and-format.png)

![La fenêtre New setting avec la taille, le format et la qualité](/img/kb/content-creation-flows/user-guide-automated-image-flow/30-new-size-setting.png)

### Lancez votre Flow

Quand tout est correct, cliquez sur **Launch flow**. Fozzels commence à la prochaine exécution. Vous trouvez les images sur la page du Flow quand elles sont prêtes à relire.

Si vous n'êtes pas prêt, cliquez sur **Save as draft**. Pour continuer plus tard, ouvrez la page du Flow et cliquez sur **Continue setup**.

## La page du Flow

Après le lancement, vous arrivez sur la page du Flow. Ici, vous suivez la progression, vous relisez les nouvelles images et vous modifiez les réglages.

### En haut de la page

- Le **nom du Flow** et son statut, par exemple **Active**. Pour modifier le nom, cliquez sur le crayon.
- Un court résumé : boutique, type d'image, nombre d'images par produit et modèle d'IA.
- **Run now** : démarrez le Flow maintenant. Vous n'avez pas à attendre la prochaine exécution.
- **Test** : testez de nouveau le Flow sur des produits, comme à l'étape 5.

En dessous, vous voyez trois cartes :

- **To do now** : le nombre d'images qui attendent votre accord, par exemple *4 images are waiting for your approval*. Elles partent vers votre boutique uniquement après votre accord. Cliquez sur **Review images** pour commencer.
- **Next run** : la date de la prochaine exécution du Flow (par exemple *Tomorrow*) et le nombre de produits qu'il traite par jour.
- **Created so far** : le nombre d'images et de produits déjà prêts.

La barre **Progress** montre combien d'images sont acceptées, en attente de votre accord, refusées ou non créées, et encore à créer.

![La page du Flow avec les trois cartes, la barre Progress et l'onglet Settings](/img/kb/content-creation-flows/user-guide-automated-image-flow/31-flow-page.jpg)

### Onglet Images : relisez vos images

Ici, vous décidez quelles images partent vers votre boutique. Utilisez les filtres **Waiting for you**, **Approved** et **All**.

Chaque carte montre le produit, son SKU et l'angle (par exemple *000001 · Close-up detail*). Elle montre aussi le statut (par exemple **To review**), la photo source et la nouvelle image. Sous chaque image, vous trouvez :

- **Approve** : l'image part vers votre boutique, à la place que vous avez définie dans le Flow.
- **Create again** : recréez l'image. Vous pouvez ajouter une remarque sur ce qui doit changer.
- **Reject** : l'image ne part pas vers votre boutique.
- **View large** : ouvrez l'image en grand, à côté de la photo source et avec son prompt.

![L'onglet Images avec des images qui attendent la relecture](/img/kb/content-creation-flows/user-guide-automated-image-flow/32-images-tab.jpg)

:::note
Les images acceptées partent automatiquement vers votre boutique. Pour retirer une image qui est déjà dans votre boutique, retirez-la dans la boutique elle-même. Si vous la refusez dans Fozzels, elle reste dans votre boutique.
:::

### Onglet Settings : vérifiez et modifiez le Flow

L'onglet **Settings** montre tout ce que le Flow fait, dans le même ordre que l'assistant. Pour modifier une section, cliquez sur **Change** à côté d'elle.

- **More images from the same run** montre les images par produit et leur place dans la galerie. Si vous avez défini une position à l'étape 6, les images prennent les places suivantes à la suite. Par exemple, avec la position 7, quatre images vont aux places 7, 8, 9 et 10.
- **What the AI reads** montre le prompt complet que Fozzels envoie pour chaque produit : tous les blocs et votre propre texte. Sous **Then, for each image**, vous voyez l'instruction en plus pour chaque angle.

À droite, vous voyez :

- **Status** : activez ou désactivez le Flow. Quand il est désactivé, il ne crée rien.
- **Progress** et l'**estimation** du coût.
- **AI model** : le modèle, son utilisation et la taille de l'image. Pour utiliser un autre modèle, cliquez sur **Change**.
- Le fonctionnement du Flow : les produits par jour, le nom du fichier, et si le Flow s'exécute de nouveau quand la photo source change.
- **Where the images go** : la place dans votre boutique, les rôles de l'image, la taille et le format, et la mention IA.

![L'onglet Settings avec les sections du Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/33-settings-tab.jpg)

![La section What the AI reads avec le prompt complet](/img/kb/content-creation-flows/user-guide-automated-image-flow/34-what-the-ai-reads.jpg)

### Onglet History

L'onglet **History** montre chaque exécution du Flow. Pour chaque exécution, vous voyez combien d'images Fozzels a créées et combien vous en avez acceptées et refusées. Vous voyez aussi si l'exécution est terminée.

## Created media (liste des lots)

Cliquez sur **Created media** sur la page du Flow pour ouvrir la liste des lots. Elle montre toutes les images du Flow au même endroit, avec leur statut.

### Statut de vos images

Quatre cartes en haut montrent combien d'images ont chaque statut :

- **To review** : vous devez les relire.
- **Approved** : prêtes, mais pas encore dans votre boutique.
- **In the shop** : en ligne dans votre boutique.
- **Failed** : elles demandent votre attention.

Sous **Image Completion List**, vous pouvez filtrer les images par statut : **All**, **To review**, **Approved**, **In shop**, **Failed** ou **Generating**. Chaque image a un point de couleur pour son statut. La légende sous la liste explique les couleurs.

Vous pouvez voir la liste de trois façons : **Review**, **Products** et **Gallery**.

### Vue Products

Cette vue a une ligne par produit et une colonne pour chaque image du Flow, par exemple *Front*, *Back*, *Side* et *Close-up detail*. Vous voyez aussi :

- Le nom du produit et le SKU. Pour ouvrir le produit dans votre boutique, cliquez sur la flèche à côté du SKU.
- Le fournisseur d'IA.
- **Review** : combien d'images du produit sont acceptées et combien attendent encore, par exemple *0/4 approved · 4 to review*.
- **Executed At** : quand Fozzels a créé les images.
- **Synchronized At** : combien d'images sont dans votre boutique, par exemple *0 of 4*.
- Le bouton **Review** : relisez les images de ce produit.

Utilisez les filtres au-dessus des colonnes pour chercher par nom, SKU ou date. Utilisez **Actions** pour traiter plusieurs produits sélectionnés à la fois. Utilisez **Column visibility** pour masquer des colonnes.

![Created media : la vue Products](/img/kb/content-creation-flows/user-guide-automated-image-flow/35-created-media-products-view.jpg)

### Vue Gallery

Cette vue montre toutes les images sous forme de cartes, avec le produit, l'angle et le statut.

![Created media : la vue Gallery](/img/kb/content-creation-flows/user-guide-automated-image-flow/36-created-media-gallery-view.jpg)

L'icône de nuage montre où Fozzels a envoyé une image. Le nombre sur l'icône montre combien de destinations ont l'image, par exemple *1* ou *0/1*. Passez la souris sur l'icône pour voir la destination et le statut de livraison :

- *Delivered*, avec la date et l'heure.
- *Waiting*, quand l'image part à la prochaine exécution planifiée.

![Une image que Fozzels a livrée à la boutique](/img/kb/content-creation-flows/user-guide-automated-image-flow/37-delivered-to-the-shop.png)

![Une image qui attend la prochaine exécution planifiée](/img/kb/content-creation-flows/user-guide-automated-image-flow/38-waiting-for-the-next-run.png)

### Vue Review

C'est la façon la plus rapide de relire. Vous voyez un produit à la fois, image par image.

- À gauche, la **Review queue** montre les produits avec leur progression, par exemple *0/4*.
- Au milieu, vous voyez la nouvelle image avec son statut, son angle et son arrière-plan, par exemple *Front · Original background*.
- À droite, **Original** montre les photos sources que l'IA a utilisées.
- Pour parcourir les images du produit, utilisez les flèches (**Image 1 of 4**) ou les miniatures en bas.

![La vue Review avec la nouvelle image, les photos d'origine et les boutons](/img/kb/content-creation-flows/user-guide-automated-image-flow/39-review-view.jpg)

Pour chaque image, vous voyez :

- **Versions** : les étapes par lesquelles l'image est passée, par exemple *Original → Even space around the product → Labelled as AI-generated*.
- **Destinations** : où va l'image et son statut, par exemple *waiting*.
- **Position**, **Roles** et **Hide on PDP** : modifiez la place dans la galerie, les rôles et la visibilité pour cette image uniquement. **Roles** et **Hide on PDP** sont disponibles pour Magento 2.

Décidez ensuite :

- **Approve** : l'image part vers votre boutique. Pour accepter toutes les autres images du produit qui attendent encore, cliquez sur **Approve all remaining**.
- **Reject** : l'image ne part pas vers votre boutique. Vous pouvez aussi refuser une image acceptée, si elle n'est pas encore dans votre boutique.
- **Regenerate** : recréez une image refusée. Voir la section suivante.

![Des images acceptées dans la vue Review](/img/kb/content-creation-flows/user-guide-automated-image-flow/40-approved-images.png)

![Une image refusée avec le bouton Regenerate](/img/kb/content-creation-flows/user-guide-automated-image-flow/41-rejected-image-regenerate.png)

Quand vous avez tout relu, vous voyez *Nothing left to review in this batch*. Pour revoir la liste complète, cliquez sur **Show all products**.

![Le message Nothing left to review in this batch](/img/kb/content-creation-flows/user-guide-automated-image-flow/42-nothing-left-to-review.jpg)

:::note
Fozzels envoie les images acceptées vers votre boutique à la prochaine exécution planifiée, dans un délai d'environ 10 minutes. Jusque-là, le statut est *Approved* et l'icône de nuage affiche *0/1*. Après la livraison, le statut devient *In shop*.
:::

### Recréez une image avec d'autres réglages

Dans la liste des lots, **Regenerate** fait plus que *Create again* dans le test. Vous pouvez modifier tous les réglages pour cette seule image. Une fenêtre s'ouvre avec ces étapes :

1. **Which AI model?**
2. **Which background?**
3. **Scene and model**
4. **Which product photos does the AI use?**
5. **Your prompt**

La fenêtre commence avec les derniers réglages que Fozzels a utilisés pour l'image. Modifiez ce dont vous avez besoin, par exemple le modèle d'IA, les photos sources, les presets ou le prompt. Cliquez ensuite sur **Create again**.

:::note
Vos modifications s'appliquent à cette image uniquement. Le Flow garde ses propres réglages. Si vous voulez la modification pour chaque produit, faites-la aussi dans les réglages du Flow.
:::

![Regenerate : l'étape du modèle d'IA](/img/kb/content-creation-flows/user-guide-automated-image-flow/43-regenerate-ai-model.jpg)

![Regenerate : les photos produit et le prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/44-regenerate-photos-and-prompt.jpg)
