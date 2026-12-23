# 3D printed gutter funnel with leaf filter for rainwater harvesting

> 📖 **Full article with step-by-step explanations (in Italian):**  
> **[Imbuto da grondaia con filtro per l'acqua piovana - www.emgi.it](https://www.emgi.it/2026/12/23/imbuto-grondaia-filtro-acqua-piovana/)**
>
> More electronics, Arduino, ESP32, Home Assistant and 3D printing projects at **[www.emgi.it](https://www.emgi.it)**

![Gutter funnel with leaf filter](images/cover.png)

A two-part funnel that goes through the bottom of a gutter and sends rainwater to a tank through a standard garden hose. The filter cap stops the leaves, is held by two flexible fins and comes out by hand for cleaning.

> The filter cap was redesigned after one of the original fins broke at its base. **The cap with the new fins has not been printed yet.** Images are renders.

## What it does

- collects rainwater from the gutter and sends it to a tank
- keeps leaves out, with 16 slots, 5 mm wide
- lets the water carry on to the downpipe when the tank is full, if you fit it upstream of the downpipe

Rainwater is almost free of limescale: good for Japanese maples, azaleas, camellias, hydrangeas, blueberries, orchids, cycads and bonsai, and for washing cars, windows and tools. **It is not drinking water.**

## Dimensions

| Part | Size |
|---|---|
| Hole in the gutter | 61 mm (funnel body 60 mm) |
| Collar | 70 mm, 2 mm thick |
| Hose barb | 19 mm, ridges 20 mm, 40 mm long |
| Garden hose | 3/4", 19 mm inside |
| Filter cap | 49 mm spigot in a 50 mm bore |
| Height above the gutter floor | about 55 mm |

## Reinforced fins

| | Before | Now |
|---|---|---|
| Width at the root | 10 mm, sharp corner | 26 mm, filleted |
| Fin | 10 mm, flat | 16 mm, curved like the bore |
| Free width (50 mm bore) | 58.9 mm | 52.4 mm |
| Estimated strain | about 7.9 % | about 1.4 % |

The strain is calculated, not measured.

![Filter cap with reinforced fins](images/filter-cap-fins.png)

## Print settings

| Part | Orientation | Resin |
|---|---|---|
| `gutter_funnel.stl` | upside down, collar on the build plate, 103 mm tall | 54 ml |
| `gutter_funnel_filter_cap.stl` | tilted 30-45°, no supports on the root of the fins | 28 ml |

- Use a tough, flexible resin (Tough 2.0 type). Standard resin is too brittle for the fins.
- Do not over-cure: the resin becomes brittle.
- Outdoors, a UV-resistant clear coat is recommended.

## Assembly

![Cutaway of the installed funnel](images/cutaway.png)

1. Drill the gutter floor upstream of the downpipe, deburr and protect the cut edge from rust.
2. Sand and degrease the collar. Spread black silicone between the gutter floor and the collar, insert the funnel and press.
3. From below, seal between the funnel wall and the outside of the gutter. Let it cure for 24-48 hours.
4. Fit the hose with a clamp, not too tight: the wall is 1.6 mm. Fix the hose to the wall so that it does not pull on the funnel.
5. Push the filter cap in, without silicone. To remove it, pull straight on the knob.

Use **neutral-cure** silicone: the acetic type corrodes zinc and copper. The collar is flat: on a round gutter, fill the whole gap under it with silicone.

Pine needles and sand get through the slots: add a fine mesh at the tank inlet, useful against mosquitoes too.

## Files

| Folder | Content |
|---|---|
| `stl/` | funnel and filter cap |
| `downloads/` | both STL files in one zip, and a preview STL with the two parts side by side |
| `images/` | renders |

Last modified: 23/12/2026

## License

3D models and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

**Author:** Massimiliano Sandrin - **[eMGi.it](https://www.emgi.it)** · Questions and comments below the article on the website.
