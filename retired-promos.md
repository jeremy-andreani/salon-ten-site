# Retired promotions

Promotions taken off the Current Specials page but kept here so nothing is lost
if we want to run them again. This file is **not** published with the website —
`build_site.py` leaves Markdown out of the upload — so it is a safe place to park
copy between runs.

To bring one back: copy its block into `promotions.html` between the
`<p class="promo-note">` line and the closing `</div>`, and check the image is
still in `img/`.

---

## Skin Renew Facial — retired 8 December 2026

Ran as a Wellness Spring offer. Image: `img/promo-skin-renew.png` (still in `img/`).

| | |
|---|---|
| Skin Renew Facial | $242 |
| Skin Renew Facial Lite | $155 |

**Kicker:** Micro + Plasma + Infusion

A luxurious, layered facial combining resurfacing, deep infusion and relaxation in
one complete treatment. Reveal smoother, firmer, more radiant skin with a fresh,
rejuvenated glow.

**Skin Renew Facial includes:** microdermabrasion treatment, plasma absorption
boost, deep serum infusion, antioxidant brightening mask, our signature 20-minute
face massage, Vitamin A brightening peel and LED skin treatment.

**Skin Renew Facial Lite includes:** microdermabrasion treatment, plasma
absorption boost, deep serum infusion and antioxidant brightening mask.

Linked to `plasma-electroporation.html` for more about plasma and electroporation.

---

## The Exhale Ritual — retired 8 December 2026

Ran as a Wellness Spring offer. Image: `img/promo-exhale.png` (still in `img/`).

| | |
|---|---|
| The Exhale Ritual | $240 |
| The Exhale Ritual Lite | $150 |

**Kicker:** Breathe in. Pause. Let go.

Slow down, switch off and sink into complete relaxation. This restorative
full-body ritual is designed to ease tension, calm the mind and leave you feeling
refreshed, rebalanced and renewed.

**The Exhale Ritual includes:** a rejuvenating face massage, hydrating antioxidant
face mask, sugar scrub back exfoliation, back, neck and shoulder massage, back of
legs and foot massage, and your choice of hand or scalp massage.

**The Exhale Ritual Lite includes:** sugar scrub back exfoliation, back, neck and
shoulder massage, and back of legs and foot massage.

---

## Reiki Body Reset with Carlissa — retired from Current Specials 8 December 2026

Promo price was $169; the standing price is $175 and the treatment still has its
own page at `reiki.html`. Image: `img/promo-reiki.png` (still in `img/`).

---

## Christmas Pamper Packages — off Current Specials 23 December 2026

The season finished. The `christmas-packages.html` page itself is untouched and
still live, with its menu and footer links, so nothing is lost — only the block on
Current Specials came off.

To run it again next November: put this back in `promotions.html`, between the
`<p class="promo-note">` line and the Fresh Start Facial, and update the dates.

```html
<article class="treatment">
  <p class="kicker">Until 23 December</p>
  <h2>Christmas Pamper Packages</h2>
  <p>Three packages put together for the season, from $159 &mdash; Sparkle &amp; Shine, Festive Refresh and All Is Calm. Buy one as a gift voucher or enjoy it yourself, up until our last day of trade on <strong>23 December</strong>.</p>
  <p class="sub-prices"><a href="christmas-packages.html">See the Christmas packages &rarr;</a></p>
</article>
```
