# NOTICE - components, authors and licences

This package is a static page that runs a PS4 browser exploit chain and loads
GoldHEN. It is assembled from open-source projects. Keep the credit line on
`index.html` and this file in place.

| Component | Where it is | Author | Licence |
|---|---|---|---|
| GamerHack PS4 exploit host (`g2all`, `style.css`, `img.jpg`) | `g2all/` | GamerHack (github.com/GamerHack/GamerHack.github.io) | No licence file published; credited, unmodified except page headings |
| afterglow kernel exploit (`g2all/slopkit/afterglow.js`, patch blobs `1200`-`1402`) | `g2all/slopkit/` | well0nez, m0zz (github.com/well0nez/afterglow-web) | AGPL-3.0 |
| GoldHEN payload (`goldhen_2.4b18.14.bin`) | `g2all/` | SiSTRo and contributors | GPL-3.0 |
| raw13g host (`jb.js`, `ps4_offsets.js`, page scaffolding) | `g2all/slopkit/` | raw13g | MIT |
| slopkit in-process primitive (`core.js`, `mem.js`, `int64.js`) | `g2all/slopkit/` | jordyidk | see upstream |
| ps4-exploit-host lineage / kernel patch lineage | - | Al-Azif, ChendoChap, TheFlow, abc, LightningMods, and others | see upstream |

Firmware coverage of the bundled chain: 5.05, 6.72, 7.00-8.52, 9.00-9.60,
10.00-11.02, 11.50-11.52, 12.00-14.02. Nothing is published for 14.04 or above.

Because the afterglow kernel exploit is AGPL-3.0, the JavaScript source served
to the console is the licence-satisfying source. If you modify those files you
must publish the modified source. The practical advice in `INSTALL-AR.txt` is
to not modify them at all.

Venom PS Store branding (this landing page, `venom.css`, `venom.manifest`,
`brand/`) is original to this package.
