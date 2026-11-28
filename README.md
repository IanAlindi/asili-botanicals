# ASILI Botanicals

A website for ASILI, an African beauty brand whose products are made purely from natural raw materials: shea, baobab, marula, rooibos, hibiscus, chebe, frankincense, rhassoul clay and black soap.

The site walks through a single Sahel day. The page colour follows the hour as you scroll (harmattan dawn, noon, ochre dusk, indigo night), and the collection rises like a sunrise, one product at a time.

**Designed by Ian Fredrick Alindi.**

## What's inside

- **The collection:** nine products, each pinned full screen in its own colour, with origin, ritual and ingredients.
- **The source:** a photograph of the raw ingredients with hotspots, linked to a hand-plotted map of Africa showing where each one comes from.
- **Shop:** filters by purpose, product stories, quantities and a bag that remembers its contents.
- **Rituals:** dawn, noon, dusk and night routines that can be added to the bag in one step.
- **The mirror:** affirmations shown over portraits.
- **Sound:** a composed African instrumental (mbira, kalimba, kora, hand drums and shaker in one key), looped seamlessly. It starts as soon as the visitor's browser allows: straight away where autoplay is permitted, otherwise with one tap on the "Enter with sound" entrance. Visitors can enter in silence, and that choice is remembered.
- Everything moves at 5.5 breaths a minute. Motion is reduced for visitors who ask their device for less motion.

## Structure

```
index.html        the whole site: markup, styles and script
assets/img/       photographs (wide photos in 1600, 2560 and 3840 px sizes)
assets/audio/     the soundtrack (150 s, 128 kbps MP3, composed with ElevenLabs Music)
og.jpg            1200x630 share card shown when the link is posted
vercel.json       caching for the images
```

There is no build step. It is a static site.

## Run it locally

```
python -m http.server 5173
```

Then open http://localhost:5173.

## Before going live

These are placeholders to replace with real details:

- Prices and product sizes
- Cooperative figures (14 cooperatives, 2,300 women, +30% above fair trade)
- Checkout and newsletter sign-up are previews. Connect a store (for example Shopify or Stripe) and a mailing list.

## Images

All photographs were generated with Seedream 5 Pro on ElevenLabs. The four wide photographs were upscaled with Topaz Image Upscale.
