# 🌌 Space Database Relationships (Room + Retrofit Example)

An example Android project demonstrating **Room database relationships** with a
space theme. The data is served as a JSON file from a public GitHub repo and
fetched with **Retrofit**, then persisted with **Room** using one-to-one,
one-to-many, and many-to-many relationships.

The structure mirrors the excellent
[NicosNicolaou16/Room_Database_Relationships](https://github.com/NicosNicolaou16/Room_Database_Relationships)
project, re-themed from rockets to galaxies.

---

## 📦 What's in this repo

| File | Purpose |
|------|---------|
| `galaxies_response.json` | The API response — a top-level array of galaxies |
| `GalaxyDtos.kt` | Retrofit/Gson DTOs + `toEntity()` mappers |
| `GalaxyEntities.kt` | Room entities, junction table, and `@Relation` wrappers |
| `IMAGES_AND_CREDITS.md` | Image download links (all public domain) |
| `images/` | Downloaded space images (you add these) |

---

## 🗂️ Data structure

The response is a **JSON array**, each element a galaxy containing all three
relationship types:

```json
[
  {
    "id": 1,
    "name": "Milky Way",
    "type": "Barred Spiral",
    "image": "…/milkyway.jpg",
    "black_hole": {              // ← ONE-TO-ONE (nested object)
      "id": 1,
      "name": "Sagittarius A*",
      "mass_solar": 4297000,
      "image": "…/sagittarius_a.jpg"
    },
    "planets": [                 // ← ONE-TO-MANY (array)
      { "id": 1, "name": "Earth", "moons": 1, "image": "…/earth.jpg" },
      { "id": 2, "name": "Mars",  "moons": 2, "image": "…/mars.jpg" }
    ],
    "missions": [                // ← MANY-TO-MANY (array, shared across galaxies)
      { "id": 1, "name": "Voyager 1", "agency": "NASA", "launch_year": 1977, "image": "…/voyager1.jpg" }
    ]
  }
]
```

### Relationship mapping

| Relationship | Space model | Rockets-repo equivalent |
|--------------|-------------|--------------------------|
| Root | `Galaxy` | `Rocket` |
| One-to-one | `Galaxy → BlackHole` | `Rocket → Height/Mass` |
| One-to-many | `Galaxy → Planets` | `Rocket → PayloadWeights` |
| Many-to-many | `Galaxy ↔ Missions` | `Rocket ↔ PayloadWeightsManyToMany` |

---

## 🚀 Setup

1. **Add the images.** Download every file listed in
   [`IMAGES_AND_CREDITS.md`](./IMAGES_AND_CREDITS.md) and place them in `images/`.
2. **Commit** `galaxies_response.json` and the `images/` folder to your repo.
3. **Replace** `USERNAME/REPO` in the JSON with your GitHub path
   (and `main` with your branch name if different).
4. **Fetch with Retrofit:**

```kotlin
interface ApiService {
    @GET("USERNAME/REPO/main/galaxies_response.json")
    suspend fun getGalaxies(): List<GalaxyDto>
}

val retrofit = Retrofit.Builder()
    .baseUrl("https://raw.githubusercontent.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()
```

> **Private repos need a token** (and embedding one in an app is insecure).
> For an example project, keep the repo **public** — raw files are then keyless.

---

## 🖼️ Images & licensing

**All images are public domain (NASA) — no attribution required.**
Full list with download links: [`IMAGES_AND_CREDITS.md`](./IMAGES_AND_CREDITS.md).

### Image source pages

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
| Generic exoplanet | https://commons.wikimedia.org/wiki/File:Gliese_876_b.jpg |

---

## 📚 Data references

Astronomical facts used in the JSON (provided for provenance):

- **Sagittarius A\*** mass ≈ 4.297 million M☉ — [Wikipedia](https://en.wikipedia.org/wiki/Sagittarius_A*)
- **Andromeda** central black hole ≈ 1.1–2.3 × 10⁸ M☉ — [Wikipedia](https://en.wikipedia.org/wiki/Andromeda_Galaxy)
- **Sombrero (M104)** SMBH ≈ 1 billion M☉ — [ESA/Hubble](https://esahubble.org/images/heic2506a/)
- **Milky Way** — [Wikipedia](https://en.wikipedia.org/wiki/Milky_Way)
- **Triangulum (M33)** — [Wikipedia](https://en.wikipedia.org/wiki/Triangulum_Galaxy)
- **Whirlpool (M51)** — [Wikipedia](https://en.wikipedia.org/wiki/Whirlpool_Galaxy)
- **Voyager 1** (NASA, 1977) — [NASA](https://www.nasa.gov/mission/voyager-1/)
- **James Webb Space Telescope** (NASA/ESA/CSA, 2021) — [NASA](https://science.nasa.gov/mission/webb/)
- **Hubble Space Telescope** (NASA/ESA, 1990) — [NASA](https://science.nasa.gov/mission/hubble/)

> ⚠️ Planet/star-system names (AX-1, TA-1, SC-1, etc.) and their moon counts are
> **fictional placeholders** for demoing relationships. Galaxy, black-hole, and
> mission facts are real.

---

## 🛠️ Tech references

- **Room** — https://developer.android.com/training/data-storage/room
- **Room relationships** — https://developer.android.com/training/data-storage/room/relationships
- **Retrofit** — https://square.github.io/retrofit/
- **Gson** — https://github.com/google/gson
- **Structure inspired by** — https://github.com/NicosNicolaou16/Room_Database_Relationships (Apache License 2.0)

---

## 📄 License / attribution

- **Images:** Public domain (NASA) — no attribution required.
- **Data/facts:** Not copyrightable — free to use.
- **Code structure:** Adapted from
  [NicosNicolaou16/Room_Database_Relationships](https://github.com/NicosNicolaou16/Room_Database_Relationships),
  licensed under the **Apache License 2.0**. If you reuse the code, keep this notice.

---

*Built as a learning/example project for Android Room database relationships.* 🚀
