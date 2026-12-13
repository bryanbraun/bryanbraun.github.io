---
title: "Filling the void left by the Roku aquarium screensaver"
date: 2026-12-12
related: [
  "How I rebuilt \"Flying Toasters\" using only CSS animations",
  "Checkboxland",
  "Music Box Fun",
  "How I choose a side project"
]
---

On December 1st, Roku [discontinued their popular aquarium screensaver, Aquatic Life](https://tech.yahoo.com/streaming/articles/roku-retires-aquatic-life-screensaver-000551157.html):

![the Aquatic Life screensaver aquarium]({{site.url}}/assets/images/aquatic-life-screensaver.webp)

For over a decade, these animated fish have graced the screens of homes worldwide, providing a calming presence during COVID, inflation, and the other recent chaos in the world. Now they are gone (and [people are not happy](https://www.change.org/p/save-roku-s-aquatic-life-screensaver-don-t-take-away-a-fan-favorite)).

If you had the aquarium enabled, Roku has now defaulted you to the "Roku City" screensaver, which is designed to include advertisements and product-placement as it sits proudly on your wall.

Fortunately Roku has a third-party screensaver directory that you can choose from.

I spent some time browsing screensavers but the results were disappointing. The vast majority were slideshows that rotated 8-10 stock images based on a common theme (horses, winter, astronomy, marine life, etc). Many were built by the same set of developers, who had clearly discovered that they could build a screensaver, copy-paste 95% of the code, and stamp out dozens of variations. I don't blame them—at least they didn't have ads like Roku City.<sup id="fnref-1"><a href="#fn-1" class="footnote-ref">1</a></sup>

I wanted something better, so I decided to publish my own screensaver: **[Pixel Scenery](https://channelstore.roku.com/details/92aa889a6d6e54a7c602730582b727e0:48bac6ed3a52b55ddf7f2a1afc2bbfa4/pixel-scenery)**

<br />

<script type="module" src="https://ascii.rest/ascii.js"></script>

<div class="breakout">
  <a href="https://channelstore.roku.com/details/92aa889a6d6e54a7c602730582b727e0:48bac6ed3a52b55ddf7f2a1afc2bbfa4/pixel-scenery" target="_blank">
    <ascii-art piece="aurora-fjord"></ascii-art>
    <noscript><img src="{{site.url}}/assets/images/desert-night.gif" alt="a screensaver from Pixel Scenery" /></noscript>
  </a>
</div>

<br />

Pixel Scenery is built around some digital artwork that I recently discovered by [Subham Kira](https://yshubham.com/)—a collection called [ascii.rest](https://ascii.rest/#scenes). I think they're stunning:

<br />
<div class="breakout">
  <ascii-art piece="cloud-sea"></ascii-art>
</div>
<br />
<div class="breakout">
  <ascii-art piece="deep-reef"></ascii-art>
</div>
<br />
<div class="breakout">
  <ascii-art piece="varanasi-ghats"></ascii-art>
</div>
<br />

Subham has created over two dozen of these scenes, fifteen of which I was able to fit into the Roku screensaver package.

Roku imposes severe constraints on it's third-party screensavers, including a maximum package size of 4 MB, no embedded videos, and a very limited animations API. This, I discovered, was the main reason why so many of Roku's existing screensavers were unimpressive. The constraints made what I thought would be an hour of work for Claude and I, into an effort that took all Thanksgiving weekend. I'm happy with the result though. There's basically nothing else like it in the screensaver catalog.

<hr class="section-divider" />

If you have a Roku TV, please consider enabling a screensaver that isn't the default (Roku City). Modern flat-screen TVs take up a huge amount of visual space, and have a big influence on the feel of your home.<sup id="fnref-2"><a href="#fn-2" class="footnote-ref">2</a></sup>

Don't let Roku turn your wall into a billboard for their products and advertisers.

***

<div class="footnotes">
  <ol>
    <li id="fn-1">
      <p>Though, the real reason 3rd party screensavers don't have ads is because <a href="https://developer.roku.com/dev/docs/screensavers#overview" target="_blank">they are prohibited by the platform</a>. Only Roku is allowed to advertise in it's screensavers. 🤷‍♂️ <a href="#fnref-1" class="footnote-backref">↩</a></p>
    </li>
    <li id="fn-2">
      <p>This was one reason we resisted putting a TV in our living room for years. We have one now, but it's a sad substitute for the artwork it replaced, and I hope we can get rid of it someday in the future. <a href="#fnref-2" class="footnote-backref">↩</a></p>
    </li>
  </ol>
</div>
