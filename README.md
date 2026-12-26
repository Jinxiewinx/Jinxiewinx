<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.webp">
  <img src="images/hero-light.webp" alt="Carbon fiber, and the software around it. CompSim on a Mac behind two iPhones showing Carnet and Roam.">
</picture>

# Simon Starbuck

I'm the composites advisor on Berkeley's Formula Electric team, and I graduate in 2027. My portfolio has the hardware and coursework. This page is the software.

**[Portfolio](https://simon-starbuck.web.app)** · **[FEB engineering apps](https://github.com/Jinxiewinx/feb-engineering-apps)** · **[Carnet](https://carnet-trips.web.app)**

## Formula Electric

### CompSim

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/compsim-dark.webp">
  <img src="images/compsim-light.webp" alt="CompSim showing the failure index on a rear-wing endplate, with a 3-point bend playback beside its load-displacement curve.">
</picture>

Composites simulation for the team, on macOS and Windows. You import CAD, define the plies and load cases, and it solves with CalculiX. It checks ply and sandwich failure, buckling, natural frequencies and the fasteners.

On the same panels, deflection lands within 0.1–1.6% of the team's ANSYS results. Core shear is within 3.5% away from fasteners, and bend stiffness is within 3.6% of our Instron tests.

### FEB engineering apps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/feb-dark.webp">
  <img src="images/feb-light.webp" alt="The FEB Composites work-order page, with open runs and one part curing.">
</picture>

I wrote these so the answers stop living in people's heads. The main app tracks parts, molds, inventory, schedule and budget alongside the work orders.

There's also a dashboard for the team's CFD reports, a Fusion add-in that plans the board stack for a mold, and 15 composites standards with short quick references for the shop. [It's all in the repo](https://github.com/Jinxiewinx/feb-engineering-apps).

## Apps

### Carnet

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/carnet-dark.webp">
  <img src="images/carnet-light.webp" alt="Three Carnet screens: the months ahead, what needs you before a trip, and a day rearranged around rain.">
</picture>

A trip companion for iPhone and web. It reads your booking emails and checks the whole trip before you go. If something changes, it moves as little as it can, and you can undo it. It won't book or pay for anything. [Visit the site](https://carnet-trips.web.app).

### Roam

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/roam-dark.webp">
  <img src="images/roam-light.webp" alt="Three Roam screens: route choices to UC Berkeley, navigation, and the car editor.">
</picture>

iPhone navigation for people who like driving. It scores routes on corners and scenery, then tells you how many minutes the fun one costs. You build a toy car in the Garage and it drives on the map in 3D. There are no speed leaderboards, on purpose.

### VS Timetable

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/timetable-dark.webp">
  <img src="images/timetable-light.webp" alt="The VS Timetable schedule for a demo semester, and a phone showing a guide's weekly availability.">
</picture>

Shift scheduling for UC Berkeley Visitor Services. Guides color in the hours they can work, and it builds the semester schedule and rosters for events like Cal Day. When it can't fill an event spot, it says why. Everyone in the screenshot is made up.

### Ibid.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ibid-dark.webp">
  <img src="images/ibid-light.webp" alt="Ibid. showing a San Francisco 1906 walk on a map, and a phone comparing Van Gogh's church at Auvers with the church today.">
</picture>

Read a book or a piece of history on a map at home, then go and walk it. Each stop has the original words and old pictures of the place. The name is a working title.

### Gallery

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gallery-dark.webp">
  <img src="images/gallery-light.webp" alt="Gallery's evening home screen on a TV, and The Harvesters by Léon Augustin Lhermitte shown as wall art.">
</picture>

The home screen I'm building for my TV. It switches between the consoles and computers, and a Claude assistant takes requests. The painting above is Lhermitte's *The Harvesters*.

### Vitals

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/vitals-dark.webp">
  <img src="images/vitals-light.webp" alt="The Vitals panel with sample data: CPU load and temperature, Claude Code tokens by project, recurring jobs and local servers.">
</picture>

A menu bar monitor for my Mac. It has the usual CPU, temperature and memory, but also which local servers are still running and how many tokens Claude Code used on each project. It lists folders that have no copy anywhere else, too. The numbers in the screenshot are made up.

## Music

### Colla Parte

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/colla-parte-dark.webp">
  <img src="images/colla-parte-light.webp" alt="Colla Parte showing a violin part, with a red line at the current note and marks for where the recording follows you or keeps its tempo.">
</picture>

Play along with a recording that follows you. You give it a PDF of the music and a recording. It listens through the microphone and changes the recording's speed to stay with you, without changing the pitch. You can also have the orchestra passages keep their own tempo.

I tested it on the first movement of Bach's A minor violin concerto with a simulated violinist. At 80% speed, the median gap between the player and the recording was 27 ms. It hasn't been tried with a person playing yet.

### Fretless

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/fretless-dark.webp">
  <img src="images/fretless-light.webp" alt="Fretless showing where each note landed on a viola fingerboard, above a chart of how sharp or flat every note was.">
</picture>

Shows where a violist's fingers land. Add a recording and it finds the notes, then measures how far off each one was, in cents and in millimeters on the string. It can also compare two takes of the same music without the score. Recordings stay in the browser. The one above is computer-made.

---

<sub>The FEB engineering apps are the only public repo here. Ibid. church photo: <a href="https://commons.wikimedia.org/wiki/File:Auvers-sur-Oise_Notre-Dame-de-l%27Assomption_974.JPG">GFreihalter</a>, <a href="https://creativecommons.org/licenses/by-sa/3.0">CC BY-SA 3.0</a>, cropped; the Ibid. image is shared under the same license. Maps in Ibid.: © OpenStreetMap contributors.</sub>
