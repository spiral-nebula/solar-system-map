# Solar System Explorer

An educational, visual-first 3D atlas of the Sun, eight planets, Pluto, major moons, and small-body belts. The map uses procedural surface textures so it runs without large downloaded image assets.

## Run locally

```sh
npm.cmd install
npm.cmd run dev
```

You can use npm instead if it is installed.

## Build and deploy

```sh
npm.cmd build
```

The static site is written to `dist/`. Deploy that folder to any static web host, such as GitHub Pages, Netlify, or Vercel. The Vite config uses relative asset paths for project subpaths.

## Explore

- Drag to rotate and scroll to zoom.
- Select a planet in the scene or bottom rail.
- Select a planet to focus it; select it again to open its moon system. Select a moon to focus on it.
- Use the home button to return to the solar system overview.

Planet and moon sizes are enlarged and distances compressed so the systems remain readable. The asteroid belt and Kuiper Belt are shown as particle bands. Orbits and positions are illustrative rather than a date-specific ephemeris.

## Surface map credits

Mercury, Venus, Earth, Mars, Jupiter, Earth's Moon, Io, Europa, Ganymede, Callisto, and Triton use local equirectangular maps from NASA/JPL's Solar System Simulator texture archive (JPL/Caltech/USGS and Voyager sources). The lunar map is NASA's 2025 LRO global color mosaic. These maps are for visualization, not scientific analysis; some include image gaps and stitched or enhanced regions. Jupiter's atmosphere and planetary textures are representative, since atmospheric features change over time. Sources: https://maps.jpl.nasa.gov/tmaps/ and https://science.nasa.gov/svs/cgi-moon-kit/.


Sun property values are adapted from the [NASA/NSSDCA Sun Fact Sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/sunfact.html); the stellar classification and evolution summary is informed by the [Sun article](https://en.wikipedia.org/wiki/Sun) and [NASA Sun facts](https://science.nasa.gov/sun/facts/).

Metallicity is shown as the present-day heavy-element mass fraction Z ≈ 0.014; apparent magnitude is as seen from Earth. The Sun's evolutionary description follows NASA's estimate that its red-giant phase begins in about five billion years and that solar mass loss expands the surviving planets' orbits.

Inner-planet property values are adapted from NASA's [NSSDCA Planetary Fact Sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/) and individual Mercury, Venus, Earth, and Mars fact sheets. Planet descriptions are informed by the linked [Mercury](https://en.wikipedia.org/wiki/Mercury_(planet)), [Venus](https://en.wikipedia.org/wiki/Venus), [Earth](https://en.wikipedia.org/wiki/Earth), and [Mars](https://en.wikipedia.org/wiki/Mars) articles. Temperature values are mean surface values; Mercury's pressure is negligible and its exosphere is not a conventional atmosphere. Habitability and colonization notes distinguish present-day surface conditions from ancient environments and speculative engineering concepts.

Outer-planet and Pluto property values and descriptions are adapted from NASA's [NSSDCA Planetary Fact Sheets](https://nssdc.gsfc.nasa.gov/planetary/factsheet/) and the [Jupiter](https://en.wikipedia.org/wiki/Jupiter), [Saturn](https://en.wikipedia.org/wiki/Saturn), [Uranus](https://en.wikipedia.org/wiki/Uranus), [Neptune](https://en.wikipedia.org/wiki/Neptune), and [Pluto](https://en.wikipedia.org/wiki/Pluto) articles. Giant-planet temperatures and radii use the 1-bar atmospheric reference level because they have no solid surface. Moon counts use NASA's latest cited counts: Jupiter 115 (April 2026), Saturn 293 (August 2026), Uranus 29 (August 2026), Neptune 16, and Pluto 5; these counts can change as new satellites are confirmed.

Displayed moon properties are adapted from JPL's [Planetary Satellite Physical Parameters](https://ssd.jpl.nasa.gov/sats/phys_par/) and NASA/NSSDCA satellite fact sheets, including the [Jovian satellite fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/joviansatfact.html). Added Jupiter moon profiles also draw on NASA pages for [Metis](https://solarsystem.nasa.gov/moons/jupiter-moons/metis/in-depth.amp), [Adrastea](https://solarsystem.nasa.gov/moons/jupiter-moons/adrastea/in-depth.amp), [Elara](https://science.nasa.gov/jupiter/jupiter-moons/elara/), and [Carme](https://science.nasa.gov/jupiter/jupiter-moons/carme/), plus the [Voyager mission fact sheet](https://science.nasa.gov/mission/voyager/fact-sheet/) for inner moon dimensions. Other added-moon descriptions draw on NASA pages for [Puck](https://science.nasa.gov/uranus/moons/puck/), [Janus](https://science.nasa.gov/saturn/moons/janus/), [Epimetheus](https://science.nasa.gov/saturn/moons/epimetheus/), [Hyperion](https://science.nasa.gov/saturn/moons/hyperion/), and [Phoebe](https://science.nasa.gov/saturn/moons/phoebe/), plus the [USGS Neptune atlas](https://pubs.usgs.gov/imap/2410/plate-1.pdf) for Proteus. Moon geology and ocean-world summaries use NASA mission references, including [Europa](https://science.nasa.gov/jupiter/jupiter-moons/europa/europa-facts/), [ocean worlds and astrobiology](https://science.nasa.gov/universe/exoplanets/life-in-our-solar-system-meet-the-neighbors/), [Saturn's moons](https://science.nasa.gov/saturn/moons/facts/), [Triton](https://science.nasa.gov/neptune/moons/triton/), and [Nereid](https://science.nasa.gov/neptune/moons/nereid/). Potential oceans and habitability are explicitly marked as inferred or uncertain; no life has been detected on these moons.

