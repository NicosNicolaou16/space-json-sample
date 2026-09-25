# 🌌 Space JSON Sample

A **shared sample dataset** — space-themed JSON plus public-domain images — hosted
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
| An image | `https://raw.githubusercontent.com/NicosNicolaou16/space-json-sample/main/images/<filename>.jpg` |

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
      "image": "…/Black_hole_NASA.jpg"
    },
    "planets": [                 // ← one-to-many (array)
      { "id": 1, "name": "Earth", "moons": 1, "image": "…/The_Earth_seen_from_Apollo_17.jpg" },
      { "id": 2, "name": "Mars",  "moons": 2, "image": "…/Mars_Viking.jpg" }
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
| `IMAGES_AND_CREDITS.md` | Where each image came from (all public domain) |
| `README.md` | This file |

No app / DTO / Room code lives here on purpose — each sample project keeps its own.

---

## 🖼️ Images & licensing

**All images are public domain (NASA) — no attribution required**, in any project.
Full download list + source pages: [`IMAGES_AND_CREDITS.md`](./IMAGES_AND_CREDITS.md).

| Object | Source |
|--------|--------|
| Milky Way | https://commons.wikimedia.org/wiki/File:Milky_Way_Galaxy.jpg |
| Black hole (Sgr A*) | https://commons.wikimedia.org/wiki/File:Black_hole_(NASA).jpg |
| Andromeda | https://commons.wikimedia.org/wiki/File:Andromeda_Galaxy_(with_h-alpha).jpg |
| Triangulum | https://commons.wikimedia.org/wiki/File:M33.jpg |
| Whirlpool (M51) | https://commons.wikimedia.org/wiki/File:Messier51_sRGB.jpg |
| Sombrero (M104) | https://commons.wikimedia.org/wiki/File:M104_ngc4594_sombrero_galaxy_hi-res.jpg |
| Earth | https://commons.wikimedia.org/wiki/File:The_Earth_seen_from_Apollo_17.jpg |
| Mars | https://commons.wikimedia.org/wiki/File:Mars_Viking_11d128.png |
| Exoplanet (Proxima b) | https://commons.wikimedia.org/wiki/File:Upsilon_Andromedae_b.jpg |
| Voyager 1 | https://commons.wikimedia.org/wiki/File:Voyager_spacecraft.jpg |
| James Webb Telescope | https://commons.wikimedia.org/wiki/File:JWST_spacecraft_model_3.png |
| Hubble Telescope | https://commons.wikimedia.org/wiki/File:HST-SM4.jpeg |
| Generic exoplanet | https://commons.wikimedia.org/wiki/File:Kepler-452b_artist_concept.jpg |

---

## 📚 Data references

Astronomical facts used (for provenance):

- **Sagittarius A\*** mass ≈ 4.297 million M☉ — [Wikipedia](https://en.wikipedia.org/wiki/Sagittarius_A*)
- **Andromeda** central black hole ≈ 1.1–2.3 × 10⁸ M☉ — [Wikipedia](https://en.wikipedia.org/wiki/Andromeda_Galaxy)
- **Sombrero (M104)** SMBH ≈ 1 billion M☉ — [ESA/Hubble](https://esahubble.org/images/heic2506a/)
- **Milky Way** — [Wikipedia](https://en.wikipedia.org/wiki/Milky_Way)
- **Triangulum (M33)** — [Wikipedia](https://en.wikipedia.org/wiki/Triangulum_Galaxy)
- **Whirlpool (M51)** — [Wikipedia](https://en.wikipedia.org/wiki/Whirlpool_Galaxy)
- **Voyager 1** (NASA, 1977) — [NASA](https://www.nasa.gov/mission/voyager-1/)
- **James Webb Space Telescope** (NASA/ESA/CSA, 2021) — [NASA](https://science.nasa.gov/mission/webb/)
- **Hubble Space Telescope** (NASA/ESA, 1990) — [NASA](https://science.nasa.gov/mission/hubble/)

> ✅ **All data is real.** Planets are only listed where real planets are known:
> the Milky Way has Earth, Mars, and the nearby exoplanet Proxima Centauri b, and
> the Whirlpool has **M51-ULS-1b**, the first planet candidate ever detected outside
> the Milky Way. Andromeda, Triangulum, and Sombrero have **no confirmed planets**,
> so their `planets` arrays are intentionally empty (a valid "zero-related-rows"
> case). Black holes are real named objects — Sagittarius A\* (Milky Way), the
> Andromeda P2 nucleus, **M33 X-7** (a stellar-mass black hole in Triangulum; M33
> has no confirmed supermassive black hole), the M51 nucleus, and the ~1-billion-M☉
> M104 (Sombrero) nucleus. Mission↔galaxy links are realistic too: Voyager 1 is
> listed only for the Milky Way (a Solar System / interstellar probe), while Hubble
> and JWST are linked to galaxies they have actually imaged.

---

## 📄 License

- **Images:** Public domain (NASA) — no attribution required.
- **Data / facts:** Not copyrightable — free to use.
- Fetch and use this dataset freely in any of your example / sample projects.

---

## ℹ️ About this data

This dataset was **generated with Claude (Anthropic)** for use in example / sample
projects. It exists because the public API I was originally using for these samples
is currently **down / unavailable**, so this self-hosted JSON serves as a stable,
reliable stand-in. The astronomical facts are real (sourced as noted above); the
structure and placeholder entries were assembled for demonstration purposes.

---
 
## 🛠️ Accuracy & known issues
 
**Found a wrong reference or fact?** Please report it via a GitHub issue or PR on
this repo — corrections are welcome and keep the sample trustworthy.
 
---

*A reusable space dataset for example / sample projects.* 🚀