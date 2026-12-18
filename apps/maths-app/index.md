---
title: Maths Practice App
meta_description: A simple way for children to practise their maths with randomly generated sums
layout: layouts/default.njk
permalink: "/apps/maths-app/"
---

{% block styles %}

<style>
  .app-intro {
    align-items: center;
    display: grid;
    gap: 2rem 4rem;
    margin-block-start: 3rem;
  }

  .app-intro h1 {
    font-size: clamp(2.2rem, 5vw + 1rem, 4.4rem);
    line-height: 1.1;
    margin-block: 1.5rem 0;
    text-wrap: balance;
  }

  .app-intro__icon {
    border-radius: 22%;
    display: block;
    height: auto;
    width: 6rem;
  }

  .app-intro__lead {
    font-size: clamp(1.4rem, 2vw + 1rem, 2rem);
    line-height: 1.25;
    text-wrap: pretty;
  }

  .app-screen {
    border: 0.5rem solid #151515;
    border-radius: 2.5rem;
    display: block;
    height: auto;
    margin-inline: auto;
    max-width: 18rem;
    width: 100%;
  }

  @media (prefers-color-scheme: dark) {
    .app-screen {
      border-color: #3d3d3d;
    }
  }

  .app-screens {
    display: grid;
    gap: 3rem 4rem;
    margin-block-start: 4rem;
  }

  .app-screens figure {
    margin: 0;
  }

  .app-screens figcaption {
    margin: 1rem auto 0;
    max-width: 18rem;
  }

  @media (min-width: 48em) {
    .app-intro {
      grid-template-columns: 3fr 2fr;
    }

    .app-screens {
      grid-template-columns: 1fr 1fr;
    }
  }
</style>

{% endblock %}

<div class="app-intro">
<div>

<img class="app-intro__icon" src="/assets/images/maths-app/icon.webp" alt="" width="256" height="256">

# {{ title }}

<p class="app-intro__lead">{{ meta_description }}.</p>

**Coming soon to iPhone and iPad.**

</div>

<img class="app-screen" src="/assets/images/maths-app/answer.webp" alt="Five sums in the app. Three answers are marked correct. Two are marked incorrect, with the right answer shown. A More questions button is at the bottom." width="660" height="1431">

</div>

## How it works

1. **Choose a level:** easy, medium, hard or very hard.
2. **Choose the sums:** addition, subtraction, multiplication, division or a mix. Easy leaves out division.
3. **Type each answer and press Check.** The app says straight away if it's correct, and shows the right answer if it isn't.
4. **Press More questions** for a new set. There are 5 sums at a time on easy and medium, and 10 on hard and very hard.

<div class="app-screens">
<figure>
<img class="app-screen" src="/assets/images/maths-app/choose.webp" alt="The app asks What do you want to practise? The choices are addition, subtraction, multiplication, division or a mix of all." width="660" height="1431" loading="lazy">
<figcaption>Practise one kind of sum, or a mix.</figcaption>
</figure>
<figure>
<img class="app-screen" src="/assets/images/maths-app/stats.webp" alt="The Stats screen for Player 1, showing 5 questions answered and 3 correct, in total and for today." width="660" height="1431" loading="lazy">
<figcaption>See how many sums they answered each day, and how many were correct.</figcaption>
</figure>
</div>

## Made for families

- **Up to 5 players:** each child has their own name, level and results.
- **Built-in breaks:** after 6 sets of sums, the app gives that child an hour's break. Brothers and sisters can still play.
- **Easy to read and use:** it has large buttons and a dark mode, follows your device's text size, and has labels for screen readers.

## Private by design

There are no accounts, no adverts and no tracking. Names and results are encrypted and stay on your device. Read the [Maths Practice App privacy policy](/apps/maths-app/privacy-policy/).

## Questions

Email [datacontroller@philthompson.co.uk](mailto:datacontroller@philthompson.co.uk).
