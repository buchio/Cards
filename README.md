<div align="center">

<h1>年賀状・干支テセレーション<br />Zodiac Tessellations</h1>

<p><strong>Annual Japanese New Year's greeting card designs (2003–2027) built with mathematical symmetry.</strong></p>

<p>
  <a href="https://buchio.github.io/Cards/"><img src="https://img.shields.io/badge/Gallery-GitHub_Pages-C93A2B?style=for-the-badge" alt="GitHub Pages Gallery" /></a>
  <img src="https://img.shields.io/badge/Years-2003--2027-222222?style=for-the-badge" alt="Years 2003-2027" />
  <img src="https://img.shields.io/badge/Cards-20-2E6F65?style=for-the-badge" alt="20 Cards" />
  <img src="https://img.shields.io/badge/Zodiacs-12%2F12-D9822B?style=for-the-badge" alt="All 12 Zodiacs" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY--NC--ND_4.0-C93A2B?style=for-the-badge" alt="CC BY-NC-ND 4.0" /></a>
</p>

<p>
  <a href="https://buchio.github.io/Cards/"><strong>Explore the Interactive Gallery &rarr;</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#gallery">Browse Collection</a>
  &nbsp;&middot;&nbsp;
  <a href="#zodiac-index">Zodiac Index</a>
  &nbsp;&middot;&nbsp;
  <a href="#about-tess">About Tess</a>
</p>

</div>

---

## Showcase

<p align="center">
  <a href="Files/2027_sheep.png"><img src="Files/2027_sheep.png" width="32%" alt="2027 Sheep Tessellation" /></a>
  <a href="Files/2026_horse.png"><img src="Files/2026_horse.png" width="24%" alt="2026 Horse Spiral Tessellation" /></a>
  <a href="Files/2024_dragon.png"><img src="Files/2024_dragon.png" width="32%" alt="2024 Dragon Tessellation" /></a>
</p>

<p align="center"><sub>2027 Sheep (未) &middot; 2026 Horse (午) &middot; 2024 Dragon (辰)</sub></p>

---

## About This Gallery

This repository collects the greeting card designs we have created for our annual Japanese New Year's cards (*nengajō*).

We (mainly my wife) love tessellation designs, and every year we draw a repeating tile pattern inspired by that year's Japanese zodiac sign (*jūnishi*). Most patterns are designed with [Tess](http://www.peda.com/tess/), then colored, edited, and composed into finished New Year's cards using **Photoshop** and **GIMP**. In 2026, we also tried building a spiral Horse tessellation in **draw.io**.

Across **2003–2027**, the collection includes **20 designs** covering **all 12 signs of the Japanese zodiac**, along with **12 `.tss` Tess source files** and **1 `.drawio.svg` vector source file**.

---

## About Tess

[Tess](http://www.peda.com/tess/) is an older piece of software, yet it remains one of the most enjoyable and practical tools ever made for symmetric pattern design.

> *"With Tess, you can quickly create attractive symmetric planar illustrations. While you draw, Tess will automatically maintain the symmetry group you have chosen; 24 rosette, all 7 frieze, and all 17 wallpaper groups are included."*

While you can certainly create symmetrical designs with Illustrator, Photoshop, or GIMP, Tess hits the sweet spot — neither too rigid nor overly complicated.

| Symmetry Group | Included in Tess |
| :--- | :---: |
| Rosette groups | **24** |
| Frieze groups | **7** |
| Wallpaper groups | **17** |
| Heesch types | **28 (29)** |

### Heesch Classification (Tess Notation)

Tess supports Heinrich Heesch's classification of asymmetric isohedral tiles (28/29 types), written as a cyclic word describing how each edge of the base polygon maps to its partner:

| Symbol | Meaning |
| :---: | :--- |
| **`T`** | Translation — paired with an opposite edge by parallel shift |
| **`C`** | Half-turn (180° rotation) — paired with itself about its midpoint |
| **`C3` / `C4` / `C6`** | Vertex rotation (120° / 90° / 60°) — pairs two adjacent edges around a shared vertex |
| **`G`** (`G1`, `G2`) | Glide reflection — paired with another edge by reflection + translation |

> *Note:* Classical Heesch types cover only **asymmetric** tiles (wallpaper groups `p1`, `p2`, `p3`, `p4`, `p6`, `pg`, `pgg` with no reflections). Mirror-symmetric designs (`cm` / `pmg`) and the non-periodic 2026 **Modulo Krinkle Tiling** are marked as outside the 28 types. Codes marked *(est.)* are inferred from visual structure / `.tss` boundary geometry and can be confirmed directly inside Tess.

Unfortunately, Tess is only distributed as a binary for Windows or Classic Mac OS. As a long-time Mac user, I originally ran it on a PowerBook (PPC). As that machine aged and felt like it could fail at any moment, I set up **SheepShaver** on my MacBook with **Mac OS 9.0.2** — and we have kept Tess alive there ever since (`Tess 1.52` → `1.70` → `1.75`).

### 2026 Side Story: Modulo Krinkle Tiling

For the 2026 Year of the Horse card, we stepped beyond Tess and tried a newly discovered pattern family called **Modulo Krinkle Tiling** — non-periodic, spiral-like monohedral tilings constructed from modular arithmetic, introduced in Miki Imura's 2025 paper ([arXiv:2506.07638](https://arxiv.org/abs/2506.07638)).

After reproducing the tiling geometry by hand in **draw.io** (`Files/2026_horse.drawio.svg`) based on the published paper, it was so much fun that I went on to build a dedicated tool: **[buchio/modulo_krinkle_tiling_editor](https://github.com/buchio/modulo_krinkle_tiling_editor)**.

### 2027 Milestone: A New Workflow with AGY

For the 2027 Year of the Sheep card, our design process reached a major turning point: only the base tessellation pattern was drawn in **Tess** (`Files/2027_sheep.tss`). Every subsequent image-editing and finishing step was completed entirely through conversation with **AGY (Antigravity)** — without opening GIMP, Photoshop, or any traditional image editor.

---

## Zodiac Index

All 12 signs of the Japanese zodiac (十二支) are represented in the archive:

| Sign | English | Years |
| :---: | :--- | :--- |
| **子** | Rat | [2008](#y2008) &middot; [2020](#y2020) |
| **丑** | Ox | [2009](#y2009) |
| **寅** | Tiger | [2010](#y2010) &middot; [2022](#y2022) |
| **卯** | Rabbit | [2023](#y2023) |
| **辰** | Dragon | [2024](#y2024) |
| **巳** | Snake | [2013](#y2013) |
| **午** | Horse | [2014](#y2014) &middot; [2026](#y2026) |
| **未** | Sheep | [2003](#y2003) &middot; [2015](#y2015) &middot; [2027](#y2027) |
| **申** | Monkey | [2004](#y2004) &middot; [2016](#y2016) |
| **酉** | Rooster | [2005](#y2005) &middot; [2017](#y2017) |
| **戌** | Dog | [2018](#y2018) |
| **亥** | Boar | [2007](#y2007) &middot; [2019](#y2019) |

---

## Gallery

> For filtering by zodiac sign, sorting, dark mode, and a fullscreen lightbox viewer, open the **[Interactive Web Gallery](https://buchio.github.io/Cards/)**.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <a id="y2027"></a>
      <h3>2027 &mdash; 未 Sheep</h3>
      <a href="Files/2027_sheep.png"><img src="Files/2027_sheep.png" width="380" alt="2027 Sheep (未)" /></a>
      <br /><sub><strong>Heesch: <code>C3C3C3C3C3C3</code></strong> &middot; <code>p3</code> &middot; Three sheep (white, pale yellow, pale green) intertwine around swirling olive horns in 120° rotational symmetry. Base drawn in Tess; all post-processing done solely via conversation with AGY (no GIMP/Photoshop).</sub>
      <br /><sub>令和9年 &middot; PNG (2212&times;1460) &middot; <a href="Files/2027_sheep.tss">2027_sheep.tss</a> (Tess 1.75 + AGY)</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a id="y2026"></a>
      <h3>2026 &mdash; 午 Horse</h3>
      <a href="Files/2026_horse.png"><img src="Files/2026_horse.png" width="320" alt="2026 Horse (午)" /></a>
      <br /><sub><strong>Non-Heesch: <code>Modulo Krinkle</code></strong> &middot; Non-periodic spiral monohedral tiling reproduced in draw.io from Miki Imura's 2025 paper (<a href="https://arxiv.org/abs/2506.07638">arXiv:2506.07638</a>), which inspired <a href="https://github.com/buchio/modulo_krinkle_tiling_editor">modulo_krinkle_tiling_editor</a>.</sub>
      <br /><sub>令和8年 &middot; PNG (1600&times;1534) &middot; <a href="Files/2026_horse.drawio.svg">2026_horse.drawio.svg</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2024"></a>
      <h3>2024 &mdash; 辰 Dragon</h3>
      <a href="Files/2024_dragon.png"><img src="Files/2024_dragon.png" width="380" alt="2024 Dragon (辰)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Repeating pink-and-white dragons holding glowing yellow orbs with cyan curled tails in staggered diagonal rows.</sub>
      <br /><sub>令和6年 &middot; PNG (1106&times;730) &middot; <a href="Files/2024_dragon.tss">2024_dragon.tss</a> (Tess 1.75)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2023"></a>
      <h3>2023 &mdash; 卯 Rabbit</h3>
      <a href="Files/2023_rabbit.png"><img src="Files/2023_rabbit.png" width="380" alt="2023 Rabbit (卯)" /></a>
      <br /><sub><strong>Heesch: <code>C3C3C3C3C3C3</code></strong> &middot; <code>p3</code> &middot; Three-color interlocking rabbits (pink, white, pale yellow) on the same 60°/120° equilateral lattice as 2014 &amp; 2027.</sub>
      <br /><sub>令和5年 &middot; PNG (2331&times;1575) &middot; <a href="Files/2023_rabbit.tss">2023_rabbit.tss</a> (Tess 1.75)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2022"></a>
      <h3>2022 &mdash; 寅 Tiger</h3>
      <a href="Files/2022_tiger.jpg"><img src="Files/2022_tiger.jpg" width="260" alt="2022 Tiger (寅)" /></a>
      <br /><sub><strong>Non-Heesch: <code>cm</code> (mirror)</strong> &middot; Symmetrical tiger faces in four earthy tones stacked densely in a brick-shifted grid.</sub>
      <br /><sub>令和4年 &middot; JPG (1400&times;1812) &middot; <a href="Files/2022_tiger.tss">2022_tiger.tss</a> (Tess 1.70)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2020"></a>
      <h3>2020 &mdash; 子 Rat</h3>
      <a href="Files/2020_rat.png"><img src="Files/2020_rat.png" width="380" alt="2020 Rat (子)" /></a>
      <br /><sub><strong>Heesch: <code>TGTG</code> <em>(est.)</em></strong> &middot; <code>pg</code> / <code>p1</code> &middot; Minimalist pink-and-white mice standing in vertical columns, tail meeting nose; <code>.tss</code> boundary pairs opposite sides with a vertical flip (<code>y&rarr;200-y</code>).</sub>
      <br /><sub>令和2年 &middot; PNG (1280&times;865) &middot; <a href="Files/2020_rat.tss">2020_rat.tss</a> (Tess 1.70)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2019"></a>
      <h3>2019 &mdash; 亥 Boar</h3>
      <a href="Files/2019_boar.jpg"><img src="Files/2019_boar.jpg" width="360" alt="2019 Boar (亥)" /></a>
      <br /><sub><strong>Heesch: <code>TGTG</code> <em>(est.)</em></strong> &middot; <code>pg</code> / <code>p1</code> &middot; Olive-green striped boars facing left with orange snouts; <code>.tss</code> boundary shares the <code>y=100</code> flipped edge structure with 2020.</sub>
      <br /><sub>平成31年 &middot; JPG (859&times;698) &middot; <a href="Files/2019_boar.tss">2019_boar.tss</a> (Tess 1.70)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2018"></a>
      <h3>2018 &mdash; 戌 Dog</h3>
      <a href="Files/2018_dog.png"><img src="Files/2018_dog.png" width="380" alt="2018 Dog (戌)" /></a>
      <br /><sub><strong>Non-Heesch: <code>cm</code> (mirror)</strong> &middot; Alternating olive and brown symmetrical dog faces tiled in staggered columns, paired with a dog photo and New Year greeting.</sub>
      <br /><sub>平成30年 &middot; PNG (1748&times;1181) &middot; <a href="Files/2018_dog.tss">2018_dog.tss</a> (Tess 1.70)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2017"></a>
      <h3>2017 &mdash; 酉 Rooster</h3>
      <a href="Files/2017_bird.png"><img src="Files/2017_bird.png" width="380" alt="2017 Rooster (酉)" /></a>
      <br /><sub><strong>Heesch: <code>TTTT</code></strong> &middot; <code>p1</code> &middot; Vivid cyan, magenta, yellow, and green birds flying diagonally on an orthogonal <code>(200,0)–(0,200)</code> translation lattice.</sub>
      <br /><sub>平成29年 &middot; PNG (1748&times;1181) &middot; <a href="Files/2017_bird.tss">2017_bird.tss</a> (Tess 1.70)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2016"></a>
      <h3>2016 &mdash; 申 Monkey</h3>
      <a href="Files/2016_monkey.png"><img src="Files/2016_monkey.png" width="380" alt="2016 Monkey (申)" /></a>
      <br /><sub><strong>Non-Heesch: <code>pmg</code> (mirror)</strong> &middot; Symmetrical monkey faces flipping upright and upside-down row by row, with one bright green monkey hidden as an Easter egg.</sub>
      <br /><sub>平成28年 &middot; PNG (1748&times;1181) &middot; <a href="Files/2016_monkey.tss">2016_monkey.tss</a> (Tess 1.70)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2015"></a>
      <h3>2015 &mdash; 未 Sheep</h3>
      <a href="Files/2015_sheep.png"><img src="Files/2015_sheep.png" width="360" alt="2015 Sheep (未)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Pastel four-color sheep with prominent blue-and-gold spiral horns tiled in a staggered brick grid.</sub>
      <br /><sub>平成27年 &middot; PNG (1134&times;912) &middot; <a href="Files/2015_sheep.tss">2015_sheep.tss</a> (Tess 1.70)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2014"></a>
      <h3>2014 &mdash; 午 Horse</h3>
      <a href="Files/2014_horse.png"><img src="Files/2014_horse.png" width="380" alt="2014 Horse (午)" /></a>
      <br /><sub><strong>Heesch: <code>C3C3C3C3C3C3</code></strong> &middot; <code>p3</code> &middot; Interlocking yellow, blue, and maroon horses on the same 60°/120° equilateral lattice as 2023 &amp; 2027.</sub>
      <br /><sub>平成26年 &middot; PNG (2176&times;1641) &middot; <a href="Files/2014_horse.tss">2014_horse.tss</a> (Tess 1.70)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2013"></a>
      <h3>2013 &mdash; 巳 Snake</h3>
      <a href="Files/2013_snake.png"><img src="Files/2013_snake.png" width="240" alt="2013 Snake (巳)" /></a>
      <br /><sub><strong>Heesch: <code>TCTC</code> <em>(est.)</em></strong> &middot; <code>p2</code> &middot; Square tiles pairing two green or yellow snakes in 180° point symmetry (yin-yang S-curve), with one lucky red-and-white (紅白) accent tile.</sub>
      <br /><sub>平成25年 &middot; PNG (485&times;698)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2010"></a>
      <h3>2010 &mdash; 寅 Tiger</h3>
      <a href="Files/2010_tiger.gif"><img src="Files/2010_tiger.gif" width="360" alt="2010 Tiger (寅)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Cheerful yellow striped tigers marching left in staggered horizontal translation rows.</sub>
      <br /><sub>平成22年 &middot; GIF (850&times;698)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2009"></a>
      <h3>2009 &mdash; 丑 Ox</h3>
      <a href="Files/2009_ox.png"><img src="Files/2009_ox.png" width="380" alt="2009 Ox (丑)" /></a>
      <br /><sub><strong>Heesch: <code>TGTG</code></strong> &middot; <code>pg</code> &middot; Horizontal frieze of colorful cows flipping upright and upside-down with a half-tile shift between rows.</sub>
      <br /><sub>平成21年 &middot; PNG (1748&times;1181)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2008"></a>
      <h3>2008 &mdash; 子 Rat</h3>
      <a href="Files/2008_rat.png"><img src="Files/2008_rat.png" width="250" alt="2008 Rat (子)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Three-color mice (purple, teal, gray) facing down-left with curling tails interlocking across the plane.</sub>
      <br /><sub>平成20年 &middot; PNG (1181&times;1654)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2007"></a>
      <h3>2007 &mdash; 亥 Boar</h3>
      <a href="Files/2007_boar.jpg"><img src="Files/2007_boar.jpg" width="360" alt="2007 Boar (亥)" /></a>
      <br /><sub><strong>Heesch: <code>C3C3C3C3C3C3</code></strong> &middot; <code>p3</code> &middot; Yellow boars whose pink snouts and tusks meet in clusters of three at 120° rotational vertices.</sub>
      <br /><sub>平成19年 &middot; JPG (850&times;698)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2005"></a>
      <h3>2005 &mdash; 酉 Rooster</h3>
      <a href="Files/2005_rooster.png"><img src="Files/2005_rooster.png" width="360" alt="2005 Rooster (酉)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Pastel roosters facing left in staggered rows, framed around a blue silhouette band reading "A Happy New Year !!".</sub>
      <br /><sub>平成17年 &middot; PNG (859&times;698)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a id="y2004"></a>
      <h3>2004 &mdash; 申 Monkey</h3>
      <a href="Files/2004_monkey.jpg"><img src="Files/2004_monkey.jpg" width="240" alt="2004 Monkey (申)" /></a>
      <br /><sub><strong>Heesch: <code>C3C3C3C3C3C3</code></strong> &middot; <code>p3</code> &middot; Classic 120° rotational vortex where three brown, yellow, and cyan monkeys spiral together by their tails.</sub>
      <br /><sub>平成16年 &middot; JPG (1181&times;1748) &middot; <a href="Files/2004_monkey.tss">2004_monkey.tss</a> (Tess 1.52)</sub>
    </td>
    <td align="center" valign="top">
      <a id="y2003"></a>
      <h3>2003 &mdash; 未 Sheep</h3>
      <a href="Files/2003_sheep.jpg"><img src="Files/2003_sheep.jpg" width="240" alt="2003 Sheep (未)" /></a>
      <br /><sub><strong>Heesch: <code>TTTTTT</code> <em>(est.)</em></strong> &middot; <code>p1</code> &middot; Wide-eyed yellow sheep with orange curling horns arranged in staggered vertical translation columns.</sub>
      <br /><sub>平成15年 &middot; JPG (1181&times;1748)</sub>
    </td>
  </tr>
</table>

---

## Repository Structure

```text
.
├── index.html   # Interactive gallery site for GitHub Pages
├── README.md    # Project overview & static gallery
├── Files/       # Artwork images (.png/.jpg/.gif) & source files (.tss/.drawio.svg)
├── _config.yml  # GitHub Pages configuration
└── LICENSE      # CC BY-NC-ND 4.0
```

## License

Copyright &copy; 2003–2027 **asanos**.

All works in this repository are licensed under the **[Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](LICENSE)** license (`https://creativecommons.org/licenses/by-nc-nd/4.0/`).

- Displayed raster images in `Files/` include an embedded **無断複製禁止** (No Unauthorized Reproduction) watermark.
- `Files/2026_horse.drawio.svg` embeds copyright metadata and a watermark layer.
- Commercial use, unauthorized reproduction, and redistribution of modified versions are prohibited.
