# 🌌 Space JSON Sample
 
A **shared sample dataset** — space-themed JSON plus freely licensed images — hosted
on GitHub and served over `raw.githubusercontent.com`. It's a reusable data source
for **any of my example / sample projects**: Android (Retrofit + Room), Compose,
iOS, web, or anything else that needs realistic JSON with nested relationships.
 
> This repo is **not tied to one project**. It's a generic, reusable data source.
> Point any sample project at the raw URL below and consume it however that project
> needs — keep your DTOs / models / persistence layer in the consuming project, not here.
 
---
 
## 🔗 How to use it
 
**Base URL**
 
```
https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/
```
 
**Endpoints**
 
| Resource | URL |
|----------|-----|
| Galaxies dataset | `https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/galaxies_response.json` |
| An image | `https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/images/<filename>` |
 
> ℹ️ Keep this repo **public** so any sample project can fetch it without a token.
> Use the **raw** URL (`raw.githubusercontent.com/...`), never the `blob` page URL.
 
---
 
## 💡 Why this dataset
 
Each galaxy demonstrates all three common database-relationship types in one place,
which makes it ideal for teaching/sample projects (Room, Core Data, SQL, ORMs, etc.):
 
| Field | Type | Relationship |
|-------|------|--------------|
| `black_hole` | object | **one-to-one** |
| `planets` | array | **one-to-many** |
| `missions` | array | **many-to-many** (same mission `id` appears in multiple galaxies) |
 
### Shape
 
```json
[
  {
    "id": 1,
    "name": "Milky Way",
    "type": "Barred Spiral",
    "image": "…/Milky_Way_Galaxy.jpg",
    "black_hole": {              // ← one-to-one (nested object)
      "id": 1,
      "name": "Sagittarius A*",
      "mass_solar": 4297000,
      "image": "…/Black_hole_%28NASA%29.jpg"
    },
    "planets": [                 // ← one-to-many (array)
      { "id": 1, "name": "Earth", "moons": 1, "image": "…/The_Earth_seen_from_Apollo_17.jpg" },
      { "id": 2, "name": "Mars",  "moons": 2, "image": "…/Mars_Viking_11d128.png" }
    ],
    "missions": [                // ← many-to-many (shared across galaxies)
      { "id": 1, "name": "Voyager 1", "agency": "NASA", "launch_year": 1977, "image": "…/Voyager_spacecraft.jpg" }
    ]
  }
]
```
 
The top level is a **JSON array**, so consumers deserialize it as a list
(e.g. `List<GalaxyDto>`).
 
---
 
## 🚀 Consuming from a sample project
 
### Android (Retrofit + Gson)
 
```kotlin
interface SpaceApiService {
    @GET("NicosNicolaou16/space-json-sample/main/galaxies_response.json")
    suspend fun getGalaxies(): List<GalaxyDto>
}
 
val retrofit = Retrofit.Builder()
    .baseUrl("https://raw.githubusercontent.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()
 
val galaxies = retrofit.create(SpaceApiService::class.java).getGalaxies()
```
 
### JavaScript / fetch
 
```js
const res = await fetch(
  "https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/galaxies_response.json"
);
const galaxies = await res.json();
```
 
### cURL
 
```bash
curl https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/galaxies_response.json
```
 
> ⏱️ `raw.githubusercontent.com` is CDN-cached (~5 min). During development,
> append `?v=<timestamp>` to bypass the cache after an edit.
 
---
 
## 📂 Repo contents
 
| Path | Purpose |
|------|---------|
| `galaxies_response.json` | The dataset (top-level array of galaxies) |
| `images/` | Space images referenced by the JSON |
| `IMAGES_AND_CREDITS.md` | Image credits, licenses and data references |
| `README.md` | This file |
 
No app / DTO / Room code lives here on purpose — each sample project keeps its own.
 
---
 
## 🖼️ Images & licensing
 
Most images are public domain, but **not all**: the Andromeda photo is CC BY 2.0, and the two
Hubble images must credit NASA/ESA. Keep these credits if you reuse the images.
 
| File in `images/` | Shows | Author / credit | License | Source |
|---|---|---|---|---|
| `Milky_Way_Galaxy.jpg` | Milky Way (artist's conception) | Nick Risinger, adapted from NASA images | Public domain (released by author) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Milky_Way_Galaxy.jpg) |
| `Black_hole_(NASA).jpg` | Generic black hole (artist's conception), used for Sagittarius A* | NASA/D. Berry | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Black_hole_(NASA).jpg) |
| `Andromeda_Galaxy_(with_h-alpha).jpg` | Andromeda Galaxy (M31) | Adam Evans | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) - **credit required** | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Andromeda_Galaxy_(with_h-alpha).jpg) |
| `M33.jpg` | Triangulum Galaxy (M33), ultraviolet | NASA/JPL-Caltech | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:M33.jpg) |
| `Messier51_sRGB.jpg` | Whirlpool Galaxy (M51) | NASA and ESA (Hubble) | Public domain, on condition that NASA/ESA is credited | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Messier51_sRGB.jpg) |
| `M104_ngc4594_sombrero_galaxy_hi-res.jpg` | Sombrero Galaxy (M104) | NASA/ESA and The Hubble Heritage Team (STScI/AURA) | Public domain, on condition that NASA/ESA is credited | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:M104_ngc4594_sombrero_galaxy_hi-res.jpg) |
| `The_Earth_seen_from_Apollo_17.jpg` | Earth | NASA/Apollo 17 crew | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Earth_seen_from_Apollo_17.jpg) |
| `Mars_Viking_11d128.png` | Surface of Mars (Viking 1 lander) | Roel van der Hoorn, from NASA Viking images | Public domain (released by author) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mars_Viking_11d128.png) |
| `Upsilon_Andromedae_b.jpg` | Upsilon Andromedae b (artist's concept), stand-in for Proxima Centauri b | NASA/JPL-Caltech | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Upsilon_Andromedae_b.jpg) |
| `Kepler-452b_artist_concept.jpg` | Kepler-452b (artist's concept), stand-in for M51-ULS-1b | NASA Ames/JPL-Caltech/T. Pyle | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kepler-452b_artist_concept.jpg) |
| `Voyager_spacecraft.jpg` | Voyager (artist's concept) | NASA/JPL | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Voyager_spacecraft.jpg) |
| `JWST_spacecraft_model_3.png` | James Webb Space Telescope (model) | NASA | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:JWST_spacecraft_model_3.png) |
| `HST-SM4.jpeg` | Hubble Space Telescope | NASA/Crew of STS-125 | Public domain (NASA) | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:HST-SM4.jpeg) |
 
- The Andromeda photo is **not** public domain: anyone reusing it must credit Adam Evans and link the CC BY 2.0 license.
- Changes: most images, including Andromeda, are reduced-size copies of the originals. Nothing else was changed.
- The planet images for Proxima Centauri b and M51-ULS-1b are artist's concepts of **other** planets. No real photo of either exists.
- NASA, ESA and the other credited authors do not endorse this project.
 
---
 
## 📚 Data references
 
- **Sagittarius A\*** (about 4.297 million solar masses): [Wikipedia](https://en.wikipedia.org/wiki/Sagittarius_A*)
- **Andromeda** central black hole (1.4 x 10^8 solar masses, range 1.1-2.3 x 10^8): [Bender et al. 2005](https://ui.adsabs.harvard.edu/abs/2005ApJ...631..280B)
- **M33 X-7** (about 15.65 solar masses, rounded to 16): [Wikipedia](https://en.wikipedia.org/wiki/M33_X-7)
- **Whirlpool (M51)** central black hole (about 1 million solar masses): [StarDate Black Hole Encyclopedia](https://blackholes.stardate.org/objects/factsheet-M51.html)
- **Sombrero (M104)** central black hole (about 1 billion solar masses): [McQuinn et al. 2016](https://arxiv.org/abs/1610.03857). Estimates differ: [NASA's Webb page](https://science.nasa.gov/missions/webb/hats-off-to-nasas-webb-sombrero-galaxy-dazzles-in-new-image/) says about 9 billion
- **M51-ULS-1b** (planet candidate, unconfirmed): [Di Stefano et al. 2020](https://arxiv.org/abs/2009.08987)
- **Voyager 1** (NASA, 1977): [NASA](https://science.nasa.gov/mission/voyager/voyager-1/)
- **Hubble** (NASA/ESA, 1990): [NASA](https://science.nasa.gov/mission/hubble/), [ESA](https://www.esa.int/Science_Exploration/Space_Science/Hubble_overview)
- **James Webb** (NASA/ESA/CSA, 2021): [NASA](https://science.nasa.gov/mission/webb/)
- **Webb observations**: [Andromeda](https://arxiv.org/abs/2309.01707), [Triangulum](https://www.esa.int/ESA_Multimedia/Images/2024/03/Webb_s_views_of_NGC_604), [Whirlpool](https://www.esa.int/ESA_Multimedia/Images/2023/08/Webb_captures_a_cosmic_Whirlpool), [Sombrero](https://science.nasa.gov/missions/webb/hats-off-to-nasas-webb-sombrero-galaxy-dazzles-in-new-image/)
 
> **Notes on the data.** Values are rounded estimates for sample use, not for research.
> `moons: 0` for Proxima Centauri b and M51-ULS-1b means **none known**. M51-ULS-1b is an
> unconfirmed candidate. M33 X-7 is a stellar-mass black hole, not a central one, because
> Triangulum has no confirmed supermassive black hole. Black-hole names for Andromeda,
> Whirlpool and Sombrero are descriptive labels, not official names. The Sombrero's galaxy
> type is debated: often listed as spiral, but McQuinn et al. describe it as a peculiar elliptical. An empty `planets` array means no known planets.
 
---
 
## 📄 License

Copyright 2026 Nicos Nicolaou

- **JSON data, documentation and workflow:** [Apache License 2.0](./LICENSE).
- **Images (`images/`):** **not** covered by the Apache License. Each image keeps its own
  license and credit, listed in [`IMAGES_AND_CREDITS.md`](./IMAGES_AND_CREDITS.md).
 
---
 
## ℹ️ About this data
 
This dataset was **generated with Claude (Anthropic)** for use in example / sample
projects. It exists because the public API I was originally using for these samples
is currently **down / unavailable**, so this self-hosted JSON serves as a stable,
reliable stand-in. The astronomical facts come from the sources
listed above; the structure was assembled for demonstration purposes.
 
---
 
## 🛠️ Accuracy & known issues
 
**Found a wrong reference or fact?** Please report it via a GitHub issue or PR on
this repo — corrections are welcome and keep the sample trustworthy.
 
---
 
*A reusable space dataset for example / sample projects.* 🚀
 