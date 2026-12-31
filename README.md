# New Year Gift Landing

A seasonal landing page for gift shopping, with a hero scene drawn entirely in CSS and SVG.

**Okan Karakoç** · [LinkedIn](https://www.linkedin.com/in/okankarakoc/) · [All projects](https://github.com/okankrkc/commerce-toolkit)

**[Open the live demo](https://okankrkc.github.io/new-year-gift-landing/)**

![Night scene with stockings on a string of lights](screenshots/hero.png)

## Why it exists

The New Year category was a plain product list with more than a hundred items. A gift shopper does not think in categories. They think "something for my mother" or "something we can wear together". The list did not answer either question.

## What I built

- A hero scene instead of a video, so there is no heavy media file to load
- **Matching pairs:** pick two sizes and add both products with one click
- **"Who is the gift for?"** filters with live product counts
- Products, prices and sizes read from the store category, so the page updates itself
- A countdown to midnight

![Matching pairs for two people, with size selection](screenshots/pairs.png)

![Product grid filtered by recipient](screenshots/filters.png)

![The page on a phone](screenshots/mobile.png)

## What changed along the way

The first version had a dark background everywhere and twelve gift boxes. It looked festive, but the products disappeared. I moved the product area to a light background, cut the boxes to six and added shadows to the cards. On phones, the headline collided with the scene and the filters wrapped over several lines, so both were reworked.

## Limits and next steps

- **Speed.** Reading sizes from product pages took 2 to 3 seconds. A later version used the platform's product service and was faster, but the first visit could still be slow because of how the platform handles sessions. This repository contains the first loader.
- **No measured result.** Sales impact was not isolated from the campaign running at the same time. Next time I would set up an A/B test before launch.
- **Accessibility.** The snow and lights respect reduced motion, but the page has not had a full screen reader test.

## Türkçe hikâye

Yılbaşı kategorisi yüzden fazla ürünün sıralandığı düz bir listeydi. Oysa hediye arayan kişi "anneme ne alsam" ya da "çocuğumla aynısını giysek" diye düşünür. Bu sayfa o iki soruya cevap vermek için yapıldı. İlk hali çok süslüydü ve ürünler kayboluyordu. Zemini açtım, süsleri yarıya indirdim, ürünleri öne çıkardım.

## Technical notes

`landing.html` is the block that was pasted into the store page. `demo-store.js` imitates the store so that the page works here. Serve the folder with any static server.

Built in December 2026.

## About this repository

- Brand names, credentials and business data have been removed. Products, prices and people are fictional, and product photos are replaced with drawings.
- Interface text and code comments are in Turkish, as in the original.
- I defined the need, the rules and the priorities, reviewed each version and made the decisions. Code and visuals were developed with Claude (AI).
- No license is granted yet. Please contact me before reusing the code.
