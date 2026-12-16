---
id: '103000400446'
title: '4.5.1. User Guide: Automated Image Flow'
sidebar_position: 14
slug: /content-creation-flows/user-guide-automated-image-flow
description: >-
  Create product images with AI for many products at once. Set up an Image Flow
  in six steps, test it on real products, launch it, and review every image
  before it goes to your shop.
---

**Image Flow** creates product images with AI for many products at once. You set up a Flow once and test it on a few real products. Fozzels then processes your whole selection. New products that match your conditions later are included too.

You set up a new Image Flow in a wizard with six steps:

1. **Store**: integration, website and store view
2. **What kind of image?**: image type, AI model and background
3. **Products**: selection, presets and product photos
4. **Enrich the image**: style, more images, rules and prompt
5. **Test**: try the Flow on real products
6. **Launch**: review and launch

The left panel shows all steps, so you always know where you are and what comes next.

:::note
Nothing goes to your shop without your approval. Every image waits for your OK first.
:::

## Step 1. Store

Go to **Image Flows** and click **Create a new flow**. The wizard opens.

In the first step, you choose where the images are for. Everything that you set up after this applies to this combination.

1. Select the **Integration**: your shop or PIM.
2. Select the **Website**. This field is available after you select an integration.
3. Select the **Store view (language)**. This field is available after you select a website.

![Step 1, Store: the fields Integration, Website and Store view](/img/kb/content-creation-flows/user-guide-automated-image-flow/01-store.jpg)

A confirmation bar then shows your selection and the number of products in that store view. For example: *Fozzels test website › Netherlands › fr · 16 products*.

![Step 1, Store: the confirmation bar with the selected store view and the number of products](/img/kb/content-creation-flows/user-guide-automated-image-flow/02-store-selected.jpg)

Click **Next: what kind of image?** to continue. The button is active only when you have selected the integration, the website and the store view.

:::note
Is your store not in the list? Connect it first under **Integrations**, then open the wizard again.
:::

## Step 2. What kind of image?

In this step, you decide what Fozzels creates: the kind of image, the AI model, the size and the background. At the top, you see the store view from step 1 and its number of products.

:::tip
Use a brand profile to save time. Click **Load brand profile** to fill in the model, size, background, presets, style and rules from a saved profile. Click **Save as brand profile** to keep the current settings for your next Flows.
:::

### Choose the kind of image

Each card shows an example before and after. Your choice determines which building blocks you see in step 4 and which size Fozzels suggests.

- **Change background**: the product stays the same. Only the background changes.
- **Packshot**: a clean product image, straight from the front, on a plain background.
- **Lifestyle or mood**: the product in a setting that suits your brand.
- **Packshot to AI model**: from a flat lay, ghost mannequin or packshot to a model who wears the product.
- **Detail or close-up**: zoomed in on the fabric, fastening, logo or finish.
- **Colour variant**: the same image in another colour from your product attributes.
- **Social or banner**: a portrait or wide image with room for text.
- **Other**: describe what you want yourself, or use an example photo in step 4.

![Step 2: the cards with the kinds of image](/img/kb/content-creation-flows/user-guide-automated-image-flow/03-kinds-of-image.jpg)

### Choose the AI model

The model determines the detail, the colour accuracy and the price per image. Fozzels has already selected the recommended option. You can change the model later, and you do not have to set up your Flow again.

- **Fast and affordable**: good for backgrounds and packshots in large volumes.
- **Standard** (recommended): reliable for lifestyle and mood images. It keeps logos and labels intact.
- **Highest quality**: for hero images, try-on and close-ups where every detail counts. Up to 4K.
- **Your choice**: select a provider (OpenAI, xAI, Alibaba Cloud or Google Gemini) and one of its models yourself.

Each card shows the model, its quality and speed, its price, and how many reference images it accepts.

![Step 2: the AI model cards and the list of providers](/img/kb/content-creation-flows/user-guide-automated-image-flow/04-ai-model.jpg)

### Choose the size

Under **Where will you use the image?**, select **Product page**, **Product page, portrait**, **Social**, **Banner** or **Other**. Fozzels then sets a matching aspect ratio and resolution.

You can also select them yourself:

- **Aspect ratio**: square, landscape or portrait formats, such as 1:1, 4:3, 16:9 or 3:4.
- **Resolution**: for example 1K or 2K.

The available formats and resolutions depend on the AI model. The **Preview** on the right shows the shape, the resolution in pixels and the estimated file size.

### Choose the background

Switch on **Which background?** to give every image the same background colour.

- Select a standard colour, such as Pure white, Light grey or Cream, or select a transparent background.
- To use your own colour, click the colour picker.
- To add a soft shadow under the product, tick **Soft shadow**.

When the background is off, the kind of image and the scene that you choose later determine the background.

![Step 2: size, background and Flow name](/img/kb/content-creation-flows/user-guide-automated-image-flow/05-size-background-and-flow-name.jpg)

### Name your Flow

Fozzels suggests a name based on your choices, for example *My Packshot · Main Website · en_US*. Change it to a name that you will recognise in your overview. To get the suggested name back, click **Restore suggestion**.

Click **Next: choose the products** to continue. Click **Back** to return to step 1.

## Step 3. Products

In this step, you choose which products get new images, which presets the AI uses and which product photos it works from.

### Which products?

If you add no conditions, the Flow includes all products of the store view. Add conditions to make the selection smaller. For example, select a category, a brand, a list of SKUs, or only products with an empty field.

- **Add condition**: choose a field, an operator (for example *is one of*) and a value.
- **Add condition group**: combine several conditions into one group.
- **Filter set**: use a saved set of conditions.
- **All conditions / Any condition**: include a product if it meets all conditions, or if it meets at least one of them.

Below the conditions, you see how many products match. For example: *A product is included if it meets all of the conditions. 1 product matches*.

![Step 3: the conditions and the Browse products block](/img/kb/content-creation-flows/user-guide-automated-image-flow/06-conditions-and-browse-products.jpg)

### Browse products (optional)

**Browse products** shows the products that match your conditions. Here you can do the following:

- **Search** for a product by name.
- **Tick products** to leave them out, or to use only the ticked products.
- **Select a different source photo for a product.**

To select a different source photo:

1. Click the photo of the product. The **Select image** window shows all photos of that product.
2. Select the photos that the AI must use.
3. Click **Save**.

The window also shows how many photos the AI model accepts per product. For example: *The flow's model takes up to 5 photos per product next to the presets*. This limit depends on the AI model that you chose in step 2.

![The Select image window with all photos of one product](/img/kb/content-creation-flows/user-guide-automated-image-flow/07-select-image-per-product.png)

:::tip
Select photos per product when only a few products need a different photo. For many products at once, use **Which product photos does the AI use?** below.
:::

### Scene and model (from your presets)

Presets keep your images consistent across all products. Click **Add preset** and choose the kind of preset:

- **Model**: a person who wears or holds the product.
- **Scene**: a setting or background.
- **Product**: another product to show next to yours.
- **Image**: an image from your media library, for example your logo.
- **Generated Media**: an image that you created earlier with Fozzels.

![The Add preset menu with the kinds of preset](/img/kb/content-creation-flows/user-guide-automated-image-flow/08-add-preset.png)

Select a saved preset from your library, or create a new one:

1. Enter a **Name**.
2. Select the **Kind**: what the image shows, for example a model, a background or a product photo.
3. Upload the file under **Media**.
4. Click **Save**.

![The New Image window with the fields Name, Kind and Media](/img/kb/content-creation-flows/user-guide-automated-image-flow/09-new-image-preset.png)

### Which product photos does the AI use?

The AI always uses the **main photo**. To give the AI more details, add more photos from the product gallery. Click **Photo 2**, **Photo 3** and so on. A selected photo has a blue tick. Click the photo again to remove it from the selection.

Your choice applies to **every product in the Flow**. Under each position, you see how many products have a photo there, for example *1 of 1 have this one*. If a product has no photo in that position, Fozzels uses its other selected photos.

![The product photos that the AI uses, with photos 2, 5 and 6 selected](/img/kb/content-creation-flows/user-guide-automated-image-flow/10-product-photos-the-ai-uses.png)

**Example:** Your Flow has 100 products, and every gallery has the same order. Photo 2 is always the front view, photo 3 is the back, and photo 4 is a close-up. Select these positions once, and the AI uses the same views for all 100 products.

:::note
Each AI model has its own maximum number of photos per product. Your presets count towards this maximum. If a product has too many selected photos, Fozzels shows a warning and leaves out the last ones.
:::

Click **Next: enrich the image** to continue.

## Step 4. Enrich the image

Fozzels now knows what kind of image you want and which product photos to use. In this step, you build your prompt from blocks. You tell the AI what it must keep, what the image looks like, and if you want more images from the same run.

Every block has a switch. Switch a block on to add it to the prompt. Switch it off to leave it out. All blocks are optional.

### What must be right

The product itself always comes from the source photo. Here you choose what else the AI must get right.

#### Attributes the image must match

The AI gets these product fields as facts, so that the colour, material and fit match what you sell. Each product gets its own values.

- Fozzels suggests fields for this Flow, for example **Product Name**, **Categories** or **Pattern**.
- To remove a field that is not relevant for the image, click **×**. A prompt with only relevant fields is clearer for the AI.
- To add other product fields, click **Add fields**.
- The percentage on each field shows how many of the selected products have a value in it.
- The colour line shows the same: blue is filled, yellow is partly filled and grey is empty. Fozzels skips an empty field for that product.

#### Details that must match

Tick the details that the AI must copy exactly from the source photo: the same shape, place, size and text. The suggestions are **Logo**, **Label**, **Print or pattern**, **Zip and buttons** and **Seams and stitching**.

![Step 4: the What must be right blocks with attributes and details](/img/kb/content-creation-flows/user-guide-automated-image-flow/11-what-must-be-right.jpg)

To add a detail that is not in the list:

1. Click **Add** below the suggestions.
2. Describe the detail, for example *embroidery on the chest*.
3. Click **Add**.

![The Add your own detail window](/img/kb/content-creation-flows/user-guide-automated-image-flow/12-add-your-own-detail.png)

### What the image looks like

These blocks set the style and composition. Fozzels remembers what you set here for your next Flows.

#### Your brand style

This block sets the light, the colours and the mood. Choose a ready style: **Warm and natural**, **Clean and bright**, **Dark and moody**, **Soft pastel** or **Editorial**. You can also describe the style in your own words, for example *soft morning light, muted greens*. Set it once, and your next Flows start with it.

#### Position and space around the product

This block sets where the product is in the image. Without this block, the AI decides.

- **Centred, space around**
- **Fills the frame**
- **Left, space on the right for text**
- **Hero: low angle, large**

Switch on **Exact space around the product** to give every image the same margin on every side:

- **5%**: little white space. The product fills the image. Good for small products.
- **10%**: a calm margin. Good for most shops.
- **15%**: more air around the product. Good for products with a lot of detail.
- **20%**: a lot of white space. Good for lifestyle shops, and for products with very different shapes.

**Why this matters:** AI makes every image a little differently. Fozzels measures each image afterwards. The front view, the back view and every product then have the same size in your shop.

:::note
- Fozzels charges the exact space like a resize.
- The exact space works only with a plain background colour from step 2. A gradient background has no single colour to measure.
:::

![The What the image looks like blocks with brand style, position and exact space](/img/kb/content-creation-flows/user-guide-automated-image-flow/13-what-the-image-looks-like.jpg)

### More images from the same run

By default, a Flow makes **one image per product**. With these blocks it makes more: other angles or poses, and other backgrounds.

:::warning
Check the number of images before you continue. Every extra angle, pose or scene is a **separate image**, and Fozzels charges each one. It is **not a collage** of several views in one picture. You also review and approve each image separately.
:::

#### Angles and poses

Show the same product from more angles, or the same model in the same outfit in more poses:

- **Front**: the base image
- **Back**: also works without a back photo
- **Side**: profile, left or right
- **Three-quarter**: front and side at once
- **From above**: top view, shows the shape
- **Close-up detail**: logo, closure, fabric
- **Open or unfolded**: where possible
- **Laid flat**: flat lay on a surface
- **Walking**: a model in motion
- **Sitting**: a model who sits

**The order of the images is fixed.** Fozzels makes the images and places them in your shop in the order of the tiles, from Front to Sitting. The order in which you tick the tiles does not matter. The first ticked tile in the list is the base image. Every other ticked tile is an extra image in the same style. Your own angles and poses come after these tiles.

![The Angles and poses tiles](/img/kb/content-creation-flows/user-guide-automated-image-flow/14-angles-and-poses.png)

:::note
If no source photo shows the back, the AI works out the back from the front and the product data. Check these images carefully in the test.
:::

To add your own angle or pose:

1. Click **Add your own angle or pose**.
2. Enter a **Name**: a short label for the tile, up to 60 characters.
3. Enter a **Description for the AI**, up to 200 characters. Describe the pose, the camera angle and the setting. For example: *the model leaning against a wall, looking over the shoulder*.
4. Click **Add**.

Your own angle adds one more image per product.

![The Add your own angle or pose window](/img/kb/content-creation-flows/user-guide-automated-image-flow/15-add-your-own-angle-or-pose.png)

#### Extra scenes

This block makes the same image again on another background. Every background that you select is an extra image.

- **Studio white**: clean, for product pages
- **Studio grey**: neutral, softer contrast
- **Lifestyle · living room**: homely, warm interior

Under **Apply to**, choose **Only the first image** or **All angles and poses**. The second option multiplies the number of images. For example, 3 angles on 2 extra scenes give 6 extra images per product, so 9 images in total.

![The Extra scenes block and the Rules block](/img/kb/content-creation-flows/user-guide-automated-image-flow/16-extra-scenes-and-rules.jpg)

:::note
A Flow makes at most **10 images per product**. If you select more angles and scenes, Fozzels asks you to select fewer.
:::

### Rules

Fozzels checks every image against these rules before the image goes to your shop.

The **Fozzels standard rules** are on for every new Flow:

- Product, logo and labels exactly as on the source photo
- No text, watermark or extra logo
- No extra products or people unless asked for
- Colour and material follow the product data
- The whole product in the image
- Realistic: no distorted hands or floating parts

If a rule does not fit your images, untick it. To add a rule, click **Add your own rule** and type it, for example *always show the product from the front*.

### Images per product

At the bottom of the step, you see all images that the Flow makes for each product. For example, **Per product this flow makes 4 images**: Front, Back, Side and Close-up detail.

Fozzels makes each image separately. You approve each image separately, and it gets its own place in the shop. The label next to each image shows its place in the product gallery. The places come from your settings in step 6 and from your store view.

![The list of images that the Flow makes per product, with their place in the gallery](/img/kb/content-creation-flows/user-guide-automated-image-flow/17-images-per-product.png)

### Your prompt

All blocks that you set come together in the **Prompt** editor. Every block is a separate part with its own label, for example **Background**, **Brand style**, **Composition and crop**, **Angles and poses** and **Image rules**. To change the settings of a block, click its gear icon. To remove a block, click **×**.

Below the blocks, you can add your own text with extra instructions for the AI. Fozzels fills in the words between double curly brackets for each product.

Near the editor, you find:

- **Attributes**: all product fields of your store. Sort them (for example by *Most filled*) or search, and add the fields that you need.
- **Snippets**: saved pieces of prompt text that you can use again.
- **Preview**: the prompt with the data of a real product.
- **Templates**: click **Save as template** to keep this prompt for other Flows. Click **Load** to start from a saved prompt.

#### Write it yourself, or ask the AI Assistant

You can write the prompt yourself: type your own instructions, add attributes and insert your snippets. You then control every word.

You can also ask the **AI Assistant**. It knows what you set up in the previous steps: the Flow, the blocks in your prompt, the rules, the angles and the background. The text that it writes fits your settings. A short request in your own words is enough, for example:

> *I need a general prompt for a packshot of jeans, without a model. Take into account the poses and rules that are already in the prompt.*

The assistant keeps your blocks as they are and writes the text that goes after them. Then choose one of these buttons:

- **Add**: add the text at the end of your prompt.
- **At cursor**: insert the text at your cursor.
- **Replace all**: replace your whole prompt with the text.
- **Copy**: copy the text to your clipboard.

Under **Notes**, the assistant explains what it took into account, for example your rules.

![The prompt editor with the AI Assistant](/img/kb/content-creation-flows/user-guide-automated-image-flow/18-prompt-editor-with-ai-assistant.jpg)

:::tip
Read the prompt before you continue. You see the result in the next step, when you test the prompt on real products.
:::

Click **Next: test on real products** to continue.

## Step 5. Test

Before you launch, test your Flow on real products from your selection. For each product, you see the source photo next to the new images, one for each angle or scene. You then know the result before the Flow processes your whole catalog.

### Choose test products

Under **Test products**, you see the products to test. The products that you tested before come first. To add another product, search your selection by name or SKU. You can test up to **10 products**.

:::note
- **A test costs tokens.** When Fozzels knows the price, it shows the price, for example *Testing one product costs about €0.32*.
- **You keep the test images.** Fozzels adds every test image to the batch list of the Flow. You can approve it and use it in your shop, so you do not pay for the same product twice.
:::

![Step 5: the list of test products](/img/kb/content-creation-flows/user-guide-automated-image-flow/19-test-products.jpg)

### Run the test

- To test one product, click **Test** next to it.
- To test all products in the list, click **Test all**.
- To remove a product from the list, click **×**.

While Fozzels makes the images, each tile shows *Creating image…*. Every tile has the name of its angle or pose, for example **Front**, **Back**, **Side** and **Close-up detail**. The order is the same as in step 4.

A counter at the top of the window shows your progress, for example *1 of 1 tested*.

![Step 5: Fozzels creates the test images](/img/kb/content-creation-flows/user-guide-automated-image-flow/20-creating-images.jpg)

### Check the results

When the images are ready, compare each one with the source photo.

![The test results: the source photo next to the new images](/img/kb/content-creation-flows/user-guide-automated-image-flow/21-test-results.jpg)

Under each image, you find three buttons:

- **Create again** (circular arrow): make this image again.
- **Approve** (✓): the image is good.
- **Reject** (✗): the image is not good.

![The buttons Create again, Approve and Reject under an image](/img/kb/content-creation-flows/user-guide-automated-image-flow/23-test-image-buttons.png)

To make an image again:

1. Click the circular arrow under the image.
2. Describe what must change, for example *less shadow, the logo larger, a warmer light*. To use the Flow as it is now, leave the field empty.
3. Click **Create again**.

Fozzels adds your note to the prompt of this image only.

![The Create this image again window](/img/kb/content-creation-flows/user-guide-automated-image-flow/22-create-this-image-again.png)

To test the whole product again, click **Again**. To hide its images, click **Collapse**.

:::tip
A note is a quick way to improve one image. If the same note helps for several images, add it to the prompt in step 4. Every product then gets it.
:::

### Look at an image in detail

Click an image to open it in a large view. At the top, you see the angle and the product, for example *Front · 5-pocket wide leg jeans | Cellma · 1 of 4*.

- **Image only / Next to the source photo**: see the new image alone, or next to the source photo. After you create an image again, you can also compare it with the version before.
- **Arrows and thumbnails**: go to the other images of this product.
- **Approve / Reject**: decide about the image here.
- **What should change? (optional)** and **Create again**: tell the AI what to change and make the image again.
- **Prompt of [angle]**: the exact prompt that the AI got for this image, with the product data filled in. To change the prompt for all products, go to step 4.

![The large view of an image with the buttons and the prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/24-image-viewer.jpg)

:::tip
Is an image different from what you expected? Read its prompt first. You see exactly which instructions the AI got.
:::

### After the test

At the bottom, you see a summary, for example *1 of 1 products tested*.

- **Are you happy with the images?** Approve the images that you want in your shop, or continue to the launch. Images that you did not approve wait in the review of the Flow.
- **Are you not happy with the images?** Go back to **step 4**, change the prompt and test again.

Click **Next: launch** to continue. To launch without a test, click **Skip the test**. We recommend that you test a few products first, especially if you create many images per product.

## Step 6. Launch

The last step shows what your Flow will do. Check everything, decide how the Flow runs, and launch it. You can change all settings later.

### Summary

The **Summary** shows your choices from the previous steps:

- The Flow name and the store
- The image type and the number of images per product
- The source photos and the products
- The building blocks and the AI model
- The number of images that you tested

To change something, click **change** next to the row. You go to that step immediately. To see your test images again, click **view** next to *Test*.

![Step 6: the Summary and the What will happen block](/img/kb/content-creation-flows/user-guide-automated-image-flow/25-summary-and-what-will-happen.jpg)

### What will happen

On the right, Fozzels explains what happens after the launch, for example:

1. From the next run Fozzels takes on 1 product per day, until all products are done.
2. Each image waits for your approval on the flow page, the source photo next to the new one.
3. Approved images go in the gallery after your own photos.

Below this, you see an **estimate** of the cost: the number of images and the expected price. If you tested the Flow, the price per image comes from the cost of your test images. Fozzels shows extra costs, such as the exact space around the product, separately.

### How the Flow runs

#### How many products per day?

Choose **10**, **25** or **50 per day**, or type your own number. Fozzels shows how many days it needs for all products in the Flow. It adds new products that match your conditions automatically.

:::tip
Choose a number that you can review. Every product gets all images of the Flow. With 4 images per product and 25 products per day, you get 100 new images to review per day.
:::

#### Who approves the images?

Each image waits for your OK on the Flow page before it goes to your shop.

### Advanced settings

Open **Advanced settings (file name, size, roles, visibility, destinations)** for more control. Fozzels has already set these up, so you need them only for special wishes.

#### File name for pushed and downloaded images

Set the file name without its extension. The default is `{name}_{generation_id}`:

- `{name}`: the product name.
- `{generation_id}`: the Fozzels ID of the image.
- The code of an attribute, for example `{color}`. Select an attribute under **Add an attribute to the file name** to insert it.

You can use letters, numbers, spaces, `_` and `-`. Fozzels changes the name to lowercase and changes spaces to `-`.

:::note
The name of an image that goes to your shop always ends in `_{generation_id}`, because Fozzels recognises its own images by it. In ZIP downloads, Fozzels uses the name as it is. Files with the same name get `_01`, `_02` and so on.
:::

#### Destinations

Destinations are the places where approved images go: your store, other stores of yours, FTP servers, or several of them together. Your store from step 1 is on by default. To add another destination, click **Add destination**.

![The Advanced settings with the file name, destinations and image position](/img/kb/content-creation-flows/user-guide-automated-image-flow/26-advanced-settings.png)

:::note
Not every platform supports every option below. Fozzels shows only the options that your platform supports.
:::

#### Image position in store

This is the position of the images in the product gallery. A lower number comes earlier: **1** is the first (featured) image. The default, **101**, places the images after the images that your store manages itself.

This option works for **Magento 2, Shopify, WooCommerce, VTEX, KatanaPIM and NextChapter**.

- In **Shopify**, you choose a place: first, 2 to 10, or last. Shopify has one gallery per product, so you cannot set the position per variant.
- On other platforms, the platform decides where it places new images.

#### Image roles in store

Choose which roles the images get in your store, for example **Base**, **Thumbnail**, **Small** or **Swatch**. This option works for **Magento 2** only.

#### More options

- **Hide pushed images on the product page**: Fozzels adds the images to the product, but your customers do not see them. *Magento 2 only.*
- **Also save the images as the default for all store views**: Fozzels saves the images for the whole product, not only for the store view of this Flow. *Magento 2 only.*
- **Replace the source image instead of adding a new one**: the new image takes the place of the source photo. Fozzels then **deletes the source photo from your store**. *Magento 2 and NextChapter.* See the details below.
- **Process the product again when its source image changes**: when the original photo in your store changes, Fozzels creates new images for that product. *Magento 2 and NextChapter.*

![The image position, the image roles and the other options](/img/kb/content-creation-flows/user-guide-automated-image-flow/27-position-roles-and-options.png)

#### Replace the source image

With **Replace the source image instead of adding a new one**, the new image takes the place of the source photo:

- In **Magento 2**, it gets the same position, label, roles and visibility as the source photo.
- In **NextChapter**, it gets the same position and the ALT texts of all languages.

You can use this option only when it is clear which photo the new image replaces. The Flow must use **only the main photo** as its source and make **one image per product**. In all other cases, Fozzels adds the new images.

:::warning
Make a copy of your original photos before you use this option. Fozzels deletes the replaced source photo from your store.
:::

#### AI label in the file

Every generated image gets an "AI-generated" label in its metadata, as the EU AI Act requires.

- **Automatic (recommended)**: Fozzels selects *Real photo edited with AI* when it made the image from a photo (product, model or scene). In other cases, it selects *Created by AI*.
- **Created by AI** or **Real photo edited with AI**: Fozzels always uses this label.

![The AI label in the file list with its options](/img/kb/content-creation-flows/user-guide-automated-image-flow/28-ai-label-in-the-file.png)

#### Image size and format

Switch this on to give every generated image an exact width and height. You can also change the format and the quality. Fozzels charges this per image and shows the price next to the title. It keeps the original image.

1. Select a **Saved setting**, or click **New setting**.
2. Enter a name for the setting.
3. Enter the **Width** and the **Height** in pixels. To change only the format, tick **Keep the original size**.
4. To fill the whole size and cut off the edges that stick out, tick **Crop to fill**. Without it, the whole image fits inside the size.
5. Select the **Format** (for example JPEG) and the **Quality** in %.
6. Click **Save setting**.

The **Resize preview** shows the result: size, scale, crop and format. To change a saved setting, click **Edit**. Fozzels shows if other Flows use the setting.

:::note
JPEG has no transparency, so transparent areas become white.
:::

![The Image size and format block with a saved setting](/img/kb/content-creation-flows/user-guide-automated-image-flow/29-image-size-and-format.png)

![The New setting window with size, format and quality](/img/kb/content-creation-flows/user-guide-automated-image-flow/30-new-size-setting.png)

### Launch your Flow

When everything is right, click **Launch flow**. Fozzels starts with the next run. You find the images on the Flow page when they are ready to review.

If you are not ready, click **Save as draft**. To continue later, open the Flow page and click **Continue setup**.

## The Flow page

After the launch, you go to the Flow page. Here you follow the progress, review the new images and change the settings.

### At the top

- The **Flow name** and its status, for example **Active**. To change the name, click the pencil.
- A short summary: store, image type, number of images per product and AI model.
- **Run now**: start the Flow now. You do not have to wait for the next run.
- **Test**: test the Flow on products again, as in step 5.

Below that, you see three cards:

- **To do now**: how many images wait for your approval, for example *4 images are waiting for your approval*. They go to your shop only after your OK. Click **Review images** to start.
- **Next run**: when the Flow runs next (for example *Tomorrow*) and how many products it processes per day.
- **Created so far**: the number of images and products that are done.

The **Progress** bar shows how many images are approved, waiting for approval, rejected or not made, and still to create.

![The Flow page with the three cards, the Progress bar and the Settings tab](/img/kb/content-creation-flows/user-guide-automated-image-flow/31-flow-page.jpg)

### Images tab: review your images

Here you decide which images go to your shop. Use the filters **Waiting for you**, **Approved** and **All**.

Each card shows the product, its SKU and the angle (for example *000001 · Close-up detail*). It also shows the status (for example **To review**), the source photo and the new image. Under each image, you find:

- **Approve**: the image goes to your shop, to the place that you set in the Flow.
- **Create again**: make the image again. You can add a note about what must change.
- **Reject**: the image does not go to your shop.
- **View large**: open the image in a large view, next to the source photo and with its prompt.

![The Images tab with images that wait for review](/img/kb/content-creation-flows/user-guide-automated-image-flow/32-images-tab.jpg)

:::note
Approved images go to your shop automatically. To remove an image that is already in your shop, remove it in the shop itself. If you reject it in Fozzels, it stays in your shop.
:::

### Settings tab: check and change the Flow

The **Settings** tab shows everything that the Flow does, in the same order as the wizard. To edit a section, click **Change** next to it.

- **More images from the same run** shows the images per product and their place in the gallery. If you set a position in step 6, the images take the next places in a row. For example, with position 7, four images go to places 7, 8, 9 and 10.
- **What the AI reads** shows the full prompt that Fozzels sends for each product: all blocks and your own text. Under **Then, for each image**, you see the extra instruction for each angle.

On the right, you see:

- **Status**: switch the Flow on or off. When it is off, it creates nothing.
- **Progress** and the **estimate** of the cost.
- **AI model**: the model, its use and the image size. To use another model, click **Change**.
- How the Flow runs: the products per day, the file name, and if the Flow runs again when the source photo changes.
- **Where the images go**: the place in your shop, the image roles, the size and format, and the AI label.

![The Settings tab with the sections of the Flow](/img/kb/content-creation-flows/user-guide-automated-image-flow/33-settings-tab.jpg)

![The What the AI reads section with the full prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/34-what-the-ai-reads.jpg)

### History tab

The **History** tab shows every run of the Flow. For each run, you see how many images Fozzels made, how many you approved and rejected, and if the run is done.

## Created media (batch list)

Click **Created media** on the Flow page to open the batch list. It shows all images of the Flow in one place, with their status.

### Status of your images

Four cards at the top show how many images have each status:

- **To review**: you must review them.
- **Approved**: ready, but not in your shop yet.
- **In the shop**: live in your shop.
- **Failed**: they need your attention.

Under **Image Completion List**, you can filter the images by status: **All**, **To review**, **Approved**, **In shop**, **Failed** or **Generating**. Every image has a coloured dot for its status. The legend below the list explains the colours.

You can see the list in three ways: **Review**, **Products** and **Gallery**.

### Products view

This view has one row per product and one column for every image of the Flow, for example *Front*, *Back*, *Side* and *Close-up detail*. You also see:

- The product name and the SKU. To open the product in your store, click the arrow next to the SKU.
- The AI provider.
- **Review**: how many images of the product are approved and how many still wait, for example *0/4 approved · 4 to review*.
- **Executed At**: when Fozzels made the images.
- **Synchronized At**: how many images are in your shop, for example *0 of 4*.
- The **Review** button: review the images of that product.

Use the filters above the columns to search by name, SKU or date. Use **Actions** to do something for several selected products at once. Use **Column visibility** to hide columns.

![Created media: the Products view](/img/kb/content-creation-flows/user-guide-automated-image-flow/35-created-media-products-view.jpg)

### Gallery view

This view shows all images as cards, with the product, the angle and the status.

![Created media: the Gallery view](/img/kb/content-creation-flows/user-guide-automated-image-flow/36-created-media-gallery-view.jpg)

The cloud icon shows where Fozzels sent an image. The number on the icon shows how many destinations have the image, for example *1* or *0/1*. Move your mouse over the icon to see the destination and the delivery status:

- *Delivered*, with the date and time.
- *Waiting*, when the image goes out with the next scheduled run.

![An image that Fozzels delivered to the shop](/img/kb/content-creation-flows/user-guide-automated-image-flow/37-delivered-to-the-shop.png)

![An image that waits for the next scheduled run](/img/kb/content-creation-flows/user-guide-automated-image-flow/38-waiting-for-the-next-run.png)

### Review view

This is the fastest way to review. You see one product at a time, image by image.

- On the left, the **Review queue** shows the products with their progress, for example *0/4*.
- In the middle, you see the new image with its status, its angle and its background, for example *Front · Original background*.
- On the right, **Original** shows the source photos that the AI used.
- To go through the images of the product, use the arrows (**Image 1 of 4**) or the thumbnails at the bottom.

![The Review view with the new image, the original photos and the buttons](/img/kb/content-creation-flows/user-guide-automated-image-flow/39-review-view.jpg)

For each image, you see:

- **Versions**: the steps that the image went through, for example *Original → Even space around the product → Labelled as AI-generated*.
- **Destinations**: where the image goes and its status, for example *waiting*.
- **Position**, **Roles** and **Hide on PDP**: change the place in the gallery, the image roles and the visibility for this image only. **Roles** and **Hide on PDP** are available for Magento 2.

Then decide:

- **Approve**: the image goes to your shop. To approve all other images of the product that still wait, click **Approve all remaining**.
- **Reject**: the image does not go to your shop. You can also reject an approved image, if it is not in your shop yet.
- **Regenerate**: create a rejected image again. See the next section.

![Approved images in the Review view](/img/kb/content-creation-flows/user-guide-automated-image-flow/40-approved-images.png)

![A rejected image with the Regenerate button](/img/kb/content-creation-flows/user-guide-automated-image-flow/41-rejected-image-regenerate.png)

When you have reviewed everything, you see *Nothing left to review in this batch*. To see the full list again, click **Show all products**.

![The message Nothing left to review in this batch](/img/kb/content-creation-flows/user-guide-automated-image-flow/42-nothing-left-to-review.jpg)

:::note
Fozzels sends approved images to your shop with the next scheduled run, within about 10 minutes. Until then, the status is *Approved* and the cloud icon shows *0/1*. After the delivery, the status changes to *In shop*.
:::

### Regenerate an image with other settings

In the batch list, **Regenerate** does more than *Create again* in the test. You can change all settings for this one image. A window opens with these steps:

1. **Which AI model?**
2. **Which background?**
3. **Scene and model**
4. **Which product photos does the AI use?**
5. **Your prompt**

The window starts with the settings that Fozzels last used for the image. Change what you need, for example the AI model, the source photos, the presets or the prompt. Then click **Create again**.

:::note
Your changes apply to this image only. The Flow keeps its own settings. If you want the change for every product, change it in the settings of the Flow too.
:::

![Regenerate: the AI model step](/img/kb/content-creation-flows/user-guide-automated-image-flow/43-regenerate-ai-model.jpg)

![Regenerate: the product photos and the prompt](/img/kb/content-creation-flows/user-guide-automated-image-flow/44-regenerate-photos-and-prompt.jpg)
