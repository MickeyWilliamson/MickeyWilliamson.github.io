# Portfolio Migration Audit — `mickeywilliamson3d.com` → `MickeyWilliamson.github.io`

*Audit completed: December 18, 2026*  
*Sources inspected: Live site (`https://www.mickeywilliamson3d.com`, 28 internal pages), Google Drive site metadata (read-only), and `MickeyWilliamson/MickeyWilliamson.github.io`.*

---

## 0. Confirmed Positioning & Site Strategy

- **Core Throughline:** **3D Art — Physical & Digital**, backed by continuous work as a museum/gallery preparator & art handler (RCVA → KIA, 2018–Present).
- **Career Direction to Lead With:**
  1. **Games & Creative Apps** (*Stonewall*, *Primal Color*, *Don't Be A Stranger*, *Guitar Chord Explorer*, interactive sketches).
  2. **3D Modeling, 3D Printing & Robotics** — practical 3D-printed museum art mounts, SketchUp gallery/exhibition modeling, functional home/workshop prints, and robotics tooling (*3 Drum Tread Calculator*).
  3. **Preparator & Art Handling** — museum installation craft, mountmaking, and SketchUp exhibition planning (connecting physical art handling with digital fabrication).
  4. **Sculpture & Ceramics Foundation** — curated highlights led by *Textured Tales* (BFA Thesis) and *Apex / Dusk / Dawn*.
- **Draft Updated Bio (for review):**
  > Mickey Williamson is a multidisciplinary 3D artist, game developer, and museum preparator based in Kalamazoo, Michigan. Starting in physical sculpture and ceramics (*Textured Tales*, WMU BFA) and continuing through years of museum art handling at the Kalamazoo Institute of Arts, his work bridges physical craft and digital technology—building indie games, interactive web apps, robotics tools, SketchUp gallery designs, and custom 3D-printed mounts and functional prints.

---

## 1. Current Site & GitHub Repo Summary

### Live Site (`https://www.mickeywilliamson3d.com`)
- **Platform:** Google Sites (281.9 MB file in Google Drive, created July 2022, last modified Dec 2026).
- **Pages & Hierarchy:** 6 top-level nav items (`Home`, `Gallery`, `Games & Apps`, `About Mickey`, `Shop`, `Contact`) with 28 total internal pages reached via in-page buttons and cards (no nav dropdowns).
- **Vibe & Visual Structure:** Earthy, studio-journal feel, but constrained by Google Sites' blocky stacked sections, horizontal dividers, and generic carousels.
  - **Colors:** Deep olive green (`#4c6121`) sticky header & buttons, warm sand/beige background (`#ede3df`), bright olive-lime hover (`#94c533`), charcoal text (`#1c1c1c`).
  - **Typography:** `Oswald` (headings/buttons), `Google Sans` / `Roboto` (body), `Source Code Pro`.
  - **Media Mix:** Image grids, multi-slide carousels, 20+ YouTube embeds, itch.io widgets, Google Drive PDF embeds (Resume/CV), Google Docs embed (thesis statement), and embedded HTML/JS web apps.
- **Technical Issues / Typos Spotted on Old Site:**
  - `/games-apps`: Second itch.io widget embed returned `429 Too Many Requests`.
  - `/tread-calculator`: Embedded calculator iframe rendered blank below the text specs.
  - `/about-mickey` vs `/contact`: Two different Bluesky handles linked (`mickw18.bsky.social` vs `mickeywilliamson3d.com`).
  - `/preparator`: *2024 West Michigan Area Show* lists dates `May 3 - August 18, 2023` (likely meant `2024`); minor typos (`permanant`, `Ashely Hunt`).
  - `/digital`: Typo `"I took at 3D modeling class"`.
  - `/gallery/horns-hooks-and-hoops`: Extra comma in title (`Horns, Hooks, and, Hoops`).

### Current GitHub Repo (`MickeyWilliamson/MickeyWilliamson.github.io`)
- Contains 3 files from a September 2026 early experiment (safe to replace when we build):
  - `README.md` — Short WIP note linking to `mickeywilliamson3d.com`.
  - `index.html` (17.5 KB) — Early prototype using Tailwind CDN, `Inter` + `Oswald`, p5.js background canvas (`Line Flow`), warm beige `#ede3df` and olive `#4c6121`.
  - `gallery.html` (20.1 KB) — Matching prototype gallery page with the same p5.js background and styling.

---

## 2. Extracted Text Worth Keeping

### Short Bio (from Home)
> Mickey Williamson is an artist and preparator based in Kalamazoo, Michigan. While at the Frostic School of Art he began creating sculptures using steel and ceramics. After graduating with a BFA he took on a 9 month ceramic residency at the Kirk Newman Art School. Now he is working as a preparator at the Kalamazoo Institute of Arts and developing games on his free time.

### Full Bio (from About Mickey)
> Mickey Williamson is a sculptor, ceramicist, and gallery preparator. They received a Bachelor of Fine Arts from Western Michigan University in December 2021. He also worked at Richmond Center of Visual Arts (Gallery @ WMU) as a Student Assistant and Preparator for 5 years. His artistic journey began when he bought his first camera at 16. Photography inspired drawings and watercolor along with the use of photoshop for fun projects. They didn't discover sculpture until they were in Kalamazoo taking foundation art classes. In 2018 Mickey began making installations and sculptures in classes with Patrick Wilson. Steel and found objects were the subjects of their work until 2020. The pandemic put a hold on some creating and working for a summer, but WMU art students were lucky enough to have limited access to the studios the first year back. Mickey began working with clay, throwing vessels on the wheel and hand-building ceramic sculptures. Mickey's senior exhibition Textured Tales was an abstract examination of the history of man and materials through sculptures made of ceramic, clay, and stone with steel foundations. He was a resident for 9 months at The Kirk Newman Art School where he made steel and ceramic sculptures. He now works at the Kalamazoo Institute of Arts as a preparator while pursuing game development on his free time.

*(Note: Good opportunity during the rebuild to unify pronouns and add robotics / creative coding into the bio.)*

### Contact Info & Links
- **Location:** Kalamazoo, MI 49006
- **Email:** `mickeywilliamsonart@gmail.com`
- **Phone (on Resume PDF):** `(517) 231-8538`
- **itch.io:** https://mickeywilliamson.itch.io/
- **GitHub:** https://github.com/MickeyWilliamson
- **Instagram:** https://www.instagram.com/mickeywilliamson3d/
- **Bluesky:** https://bsky.app/profile/mickeywilliamson3d.com *(also `https://bsky.app/profile/mickw18.bsky.social` on About)*
- **YouTube:** https://www.youtube.com/channel/UCY50Hjklnsa4SqMOpCmm0dg
- **Reddit:** https://www.reddit.com/user/MickeyWilliamson3d/
- **TikTok:** https://www.tiktok.com/@mickeywilliamson3d
- **Threads:** https://www.threads.net/@mickeywilliamson3d
- **Facebook:** https://www.facebook.com/mickey.williamson.790
- **Shop (Square):** https://mickey-williamson-art.square.site/ *(currently marked "Art Currently Not For Sale")*
- **Mailing List:** https://mickey-williamson-art.square.site/mailing-list
- **Resume PDF (Drive):** https://drive.google.com/file/d/1yhD2Kw0vTPd_gZ_KHSRG_OgihUoUvfZq/preview
- **Artist CV PDF (Drive):** https://drive.google.com/file/d/1gD0puj3cdZqy771tXc27151jO9nT6zPz/preview
- **Textured Tales Artist Statement Doc:** https://docs.google.com/document/d/1t4aSlaHP26stmeDkfxSlZ3apTRhYlO2vbuNbZq-V47A/preview

---

## 3. Extracted Projects & Content Inventory

### Games & Web Apps
1. **Stonewall** (v0.15, 2025–2026)
   - *Links:* Web/iPhone: https://mickeywilliamson.github.io/Stonewall/ | Android APK: https://github.com/MickeyWilliamson/Stonewall/releases/tag/APK
   - *Description:* Build your farm one stone at a time in Stonewall, a relaxing, low-stress physics puzzle. Enjoy this cozy hand painted watercolor farming game. Inspired by the rolling hills of Ireland, where centuries of hand stacked stone walls cross sheep speckled pastures. Stack stones to expand your farm and discover rare, colorful sheep. Build your pasture one stone at a time in a satisfying Tetris-like puzzle game. Give your sheep fun names and watch them graze. Playable directly in your browser on iPhone (Add to Home Screen offline fullscreen app) and PC, or downloadable as a native Android APK.
2. **Primal Color**
   - *Link:* https://mickeywilliamson.github.io/PrimalColor/
   - *Description:* *(No written description on old site — link only. Add summary during rebuild.)*
3. **Don't Be A Stranger** (2023)
   - *Links:* https://mickeywilliamson.itch.io/ | Jam: https://itch.io/jam/20-second-game-jam-2023
   - *Description:* First game jam submission (The 20 Second Game Jam 2023). A nostalgic self-reflection exercise disguised as a Gameboy-style elevator simulation.
4. **Guitar Chord Explorer**
   - *Link:* Embedded web app on `/guitar-chord-explorer`
   - *Description:* Interactive Fretboard & Theory Analyzer with Strum/Pick audio playback, chord detection, active notes, theory insights, and a progression builder.

### Interactive Canvas Sketches
5. **Line Flow** — https://mickeywilliamson.github.io/LineFlow/
6. **Anthozoa** — https://mickeywilliamson.github.io/Anthozoa/
7. **Orbital Shapes** — https://mickeywilliamson.github.io/OrbitalShapes/

### Robotics / Engineering Tools
8. **3 Drum Tread Calculator**
   - *Extracted specs:* `PCD = 38.8mm`, `Drum Diameter = 34mm`, `Tooth Pocket Count = 10` (embedded calculator was blank on old site).

### Sculpture & Installation — *Textured Tales* (BFA Thesis Exhibition, Nov 15–19, 2021)
*Overview:* Senior thesis show at WMU for BFA. Ceramic sculptures incorporating steel architecture; textures discovered from ceramic experiments inspired rock-like and mountainous forms.
- **Impending Improvement** (Nov 15–19, 2021 | Steel, stone, wood, & strap)
  - *Description:* The sculpture is made up of a few main components steel and rock which relate to the largest ancient and modern structures. The other supporting elements are the logs and straps that have been used to move the large building materials. The ladder physically protrudes like a crane hoisting the steel off the ground. Concurrently acting as a metaphor for growth and the urge to build bigger. It also proves the physical limits of the materials in our environment as the ladder cannot be infinite due to gravity. My personal compulsion to climb is contrasted by most others’ fear of heights, there is some irony in the necessity to build taller. This piece is satirical, relating to the belief that aliens once comingled with humans and built the pyramids. The stone should roll on the logs from the weight of the beam, but it remains stagnant. Similar to the thought that ancient humans could not move such large rocks and did not understand simple mechanisms. I think it is a fun mental exercise to consider the craziest possibilities of our history on earth.
  - *Videos:* `1527jXAQTM0` (Install Timelapse), `ZCcs-MYwUuY`, `50ZI-ksQGcs`.
- **Education Foundation** (2021; 2023 West Michigan Area Show Honorable Mention @ KIA | Book, steel, & ceramic)
  - *Description:* We are in a new era of information acquiring and distributing. The internet can hold all literature and more. I have always been frustrated with the task of reading a book and mostly avoided it. I get most of my information from the internet and the people I talk to. The wood-fired book at the bottom of the column looks fossilized to represent how old most of the stories are we have to read in school. The column form relates to institutions which at the time seems to be routinely flawed. My hope is that when education systems can adapt to modern minds the rest of the world will follow.
  - *Videos:* `meshlkYFMaM`, `QLlIfNd0MV4`.
- **Fossilized Rock Wall** (2021 | Wood-fired ceramics)
  - *Description:* I have a childlike craving to climb things. I climb trees mostly, but the acceptable place to climb as an adult is in a gym with a rock wall. Climbing outside is much more diverse and I enjoy feeling the organic textures. The texture of raw wood-fired ceramics reminds me of the natural rock walls I try to scale when I find them in my travels. The texture of organic material has been aged and affected by so much in its long history. Sometimes the rock or bark flakes away as I climb, leaving them permanently scarred by me. I become a part of its story told through the texture of the object. Galleries are always full of enticing objects that I want to interact with. The unsatisfied urge to touch those works is what drives me to create and why I want to work in galleries. It gives me an opportunity to interact with the work intimately.
  - *Video:* `yPefcKkje-8`.
- **Stalagmite Bite** (2021 | Wood-fired ceramics & steel)
  - *Description:* Stalagmites take hundreds of years to build up on the bottom of cave floors. The minerals add on the surface much like the wood firing process. I like the idea of having a contemporary object with an aged texture which creates a curious timeline for it to live in. The placement of the ceramic forms and the structure holding them creates a potential biting motion as the stalactite form pulls down on the steel support. The stalactite and stalagmite function as a menacing entrance to a cave, like the teeth of a predator.
  - *Videos:* `yK1FPOkBXdw`, `mH4YiQpCjH8`.
- **Distant Landscape** (2021 | Gas-fired ceramics & steel)
  - *Description:* These cracked, rocky chunks of ceramics sit on top of steel structures holding them above an implied water level. The islands are isolated from other landmasses. They seem natural but slightly tampered with. The cave is a reference to prehistoric life while the form is ironically on a rather advanced architectural structure.
  - *Videos:* `TAq4a0N5umM`, `4lyV6U7ZvFw`.
- **Mountain Coverage** (2021 | Wood-fired ceramics & steel)
  - *Description:* There is shared protection between the two ceramic forms. The sheet shelters the mountain from the sky while the mountain is the base for the sheet to sit upon. The steel rods are the visible intervention of man to help raise the sheet higher in an attempt to counteract climate change. This narrative of us recognizing our mistakes and actively working to improve is a narrative I hope finds its way to our current climate crisis.
  - *Videos:* `S683RAqxqGk`, `lfHQihJUeRo`.
- **Entertainment Center** (2021 | Clay)
  - *Description:* My life has evolved alongside the computer. It has been a useful tool for countless tasks. While socially distancing I relied heavily on technology to communicate and pass time. It was easy to get caught up in the two-dimensional reality on the screen. Sculpting with physical materials is a peaceful escape from a reality consumed by technology. This clay form consists of a screen on top of a plug-like base. The raw material anthropomorphizes the computer, it is fleshy and has yet to go through its maturing process of being fired. As the clay dries out this week it will change and may fall apart, showing our struggling relationship with computers during the unprecedented time of the pandemic.
  - *Videos:* `mCbSLgH-QTw`, `g8_lgEEu7iU`.
- **Horns, Hooks, and Hoops** (2021 | Wood-fired & gas-fired ceramics)
  - *Description:* These similar ceramic forms were fired in two different kilns. The pieces from the gas kiln were treated with a dark wash while the wood-fired pieces were left raw. I see each form as a body. Each body is bare and their interactions are vulnerable and sincere.
  - *Videos:* `ivxZcOxGkfc`, `P5POlHmGK2A`.
- **Wave, wave back** (2021 | Wood-fired ceramics)
  - *Description:* The texture on this piece is angular and rugged. Its surface has warm flashing from the firing process. The fluid-like form is frozen in time displaying permanent energy between the two pieces. This work sets the stage for Textured Tales with a simple interaction. There is not a physical connection however, the main wave is influencing the other form. There is a relationship between the objects. A relationship between the object and the audience. The work can also be a spark for conversation between the viewers.
  - *Videos:* `jEDkoiEqB6A`, `MjPXgsC5s5w`.

### Standalone Sculptures & Installations
- **Apex, Dusk, & Dawn** (2022–2023, Kirk Newman Art School Residency) — *Apex* (Steel & acrylic painted ceramic), *Dusk* (Steel), *Dawn* (Steel). Featured as "Recent Works" on Home.
- **Tree Installations — Suspended Education & Nesting Clay** (2019)
  - *Suspended Education (Desk chair & rope):* Installed and documented about a year before Covid-19 hit (working title: *Desk in a Sycamore*). Revisited the name after a year of social-distance schooling.
  - *Suspended Education with Lights:* Long-exposure light-trail photo running from camera and climbing 20 feet up the sycamore in 30 seconds with a flashlight.
  - *Nesting Clay:* Endurance performance piece carrying a large piece of clay to the top of the campus sycamore tree (YouTube: `tKXR7P3DiOc`).
- **Pendulum Claw** — Suspended steel & ceramic pendulum sculpture (8 photos).
- **Artillery Allegiance** (2019 | Steel sculpture).
- **Organic Spire** (2022 | Wood carving).
- **Collaboration with Olivia Ford** (featured on Gallery).
- **Earlier Student Sculptures:** *Equilibrium Artifact* (2019, Cast Bronze), *Cosmic Support* (2018, Carved Foam), *Space In-between* (2019, Installation), *We Want to Explore* (2018, Installation), *Bronze & Copper Pins*.

### Preparator Work (2018–Present)
- **Intro:** From 2018–2023 worked at the Richmond Center for Visual Arts (WMU) as a gallery preparator, assisting in over 50 exhibition installations. Currently a preparator at the Kalamazoo Institute of Arts (KIA).
- **Selected Exhibitions Installed (22 listed on old site):**
  - *KIA (2022–2026):* Future Now: Virtual Sneakers to Cutting-Edge Kicks (2026), Taekyeom Lee: Designed, Printed & Fired (2025–2026), Washi Transformed (2025–2026), Powerful Forces (2024–2025), Legendary Voices (2024–2025), Clearly Indigenous (2024), 2024 West Michigan Area Show, Kyungmi Shin: A Story to Finding Us (2024), American Realism 1900–1950 (2024), 2023 West Michigan Area Show (also featured *Education Foundation*), Sugoi! 200 Years of Japanese Art (2023), Expressions in Paper and Clay (2023), Art, Music & Feminism in the 1950s (2023), Unmasking Masculinity (2022).
  - *RCVA / WMU (2018–2022):* We've Only Just Begun (2022), Wild Corporation — Mimi Kato (2021), Eyes on Ukraine (2021), Dwayne Lowder (2020), >1 Celebrating Design + Community (2019), Only The Shallow Know Themselves (2019), Christina Quarles (2019), On The Inside Out — Hank Willis Thomas et al. (2018).
- **Good Quote (from *Smoke and Mirrors*):** *"Working in the galleries has taught me how to handle artwork carefully and professionally... The small details and flaws around the gallery have become more visible to me and easier to fix."*

### Other Galleries on Old Site
- **Ceramics:** 86 vessel/mug/sculptural ceramic photos (no text).
- **3D & 2D Digital:** Fusion360, Mudbox, Blender class works (*Futuristic Brutalist Architect*, *Hybrid Camel*, *Octopus*, 2D Digital).
- **Drawings & Paintings:** 38 works (*Recent paintings 2022–23*, *BFA Works & Sketches*).
- **Photography & Alaska:** 28 general photos + 19 Alaska travel photos.
- **Sketches & Blueprints (`/ideas`):** 5 process sketches/blueprints.
- **Videos (`/videos`):** 20 raw YouTube embeds (mostly sculpture turnarounds & install timelapses).
- **Other Exhibitions:** *Throughlines* (2023 KIA Residency), *Smoke and Mirrors* (2021), *Annual Student/Sculpture/Print/Foundation Exhibitions* (2018–2022).

---

## 4. Recommended Split: Keep on Main Site vs. Move to Archive / Cut

### ✅ Keep on Main Site (Curated Core Portfolio)
Focus the main site around your 4 strongest pillars: **Games & Interactive Apps**, **Creative Coding / Sketches**, **Robotics & Engineering Tools**, **Sculpture & Ceramics**, and **Preparator / Art Handling**.

| Category | Project | Folder Slug | Why Keep |
| :--- | :--- | :--- | :--- |
| **Games & Apps** | **Stonewall** (2025–2026) | `stonewall` | Flagship playable game; strong hand-painted watercolor identity. |
| **Games & Apps** | **Primal Color** | `primal-color` | Active flagship game project. |
| **Games & Apps** | **Don't Be A Stranger** (2023) | `dont-be-a-stranger` | Finished 20 Second Game Jam release on itch.io. |
| **Games & Apps** | **Guitar Chord Explorer** | `guitar-chord-explorer` | Polished interactive web tool combining music & UI engineering. |
| **Sketches** | **Line Flow**, **Anthozoa**, **Orbital Shapes** | `sketches/` | Great lightweight interactive canvas demos & optional background art. |
| **Robotics / Tools** | **3 Drum Tread Calculator** (+ new robotics builds) | `tread-calculator` | Bridges mechanical/3D-printing robotics work with custom web tooling. |
| **Sculpture** | **Textured Tales (BFA Thesis, 2021)** | `textured-tales` | Strongest cohesive body of sculpture (*Impending Improvement*, *Education Foundation* [Honorable Mention], *Fossilized Rock Wall*, *Stalagmite Bite*, *Distant Landscape*, *Mountain Coverage*, etc.). |
| **Sculpture** | **Apex, Dusk, & Dawn** (2022–2023) | `apex-dusk-dawn` | Recent Kirk Newman residency steel & ceramic works. |
| **Sculpture** | **Tree Installations** (*Suspended Education* & *Nesting Clay*, 2019) | `tree-installations` | Memorable, distinctive site-specific installation & long-exposure photos. |
| **Sculpture** | **Pendulum Claw** | `pendulum-claw` | Kinetic/suspended steel & ceramic sculpture with strong visual drama. |
| **Sculpture** | **Artillery Allegiance** (2019) | `artillery-allegiance` | Strong standalone steel sculpture. |
| **Sculpture** | **Organic Spire** (2022) | `organic-spire` | Shows range in wood carving. |
| **Ceramics** | **Selected Ceramics** (curated ~10–12 pieces) | `ceramics-selected` | Keep only your strongest vessels instead of an 86-photo grid. |
| **Art Handling** | **Preparator Work (KIA & RCVA, 2018–Present)** | `preparator-work` | Major professional strength (50+ exhibitions, museum-level art handling). |

### 📦 Move to Archive / Cut
- **Early School Assignments (Move to Archive or Cut):** *Cosmic Support* (2018 foam), *Space In-between* (2019), *We Want to Explore* (2018), *Equilibrium Artifact* (2019), *Bronze & Copper Pins*, *Annual Foundation / Print / Student / Sculpture Exhibitions* (keep as line items on your CV, not full pages).
- **Early 3D Class Exercises (`3D & 2D Digital`):** *Futuristic Brutalist Architect*, *Hybrid Camel*, *Octopus*, and 2D exercises — move to Archive unless replaced by newer game/robotics 3D models.
- **Bulk Uncurated Galleries:** The remaining ~75 *Ceramics* photos, *Drawings & Paintings* (38 works), and *Photography / Alaska* (47 travel photos). Keep an optional lightweight Archive page if you want them accessible, or leave them off the main nav so the portfolio stays sharp.
- **Standalone `/videos` Page & `/ideas` Page:** Cut as separate pages; instead, embed the best videos (like the *Impending Improvement* timelapse and *Nesting Clay*) and blueprints directly inside their matching project pages.
- **Smoke and Mirrors Page:** Fold your gallery-work reflection quote into the *Preparator Work* or *About* page instead of keeping a separate student show page.
- **Shop "Not For Sale" Banner & Broken Embeds:** Remove the "Art Currently Not For Sale" apology from the homepage (re-add Shop when active), remove the broken second itch.io embed, and drop the duplicate Bluesky link.
