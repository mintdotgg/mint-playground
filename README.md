# Mint Playground

Play open-source Three.js browser games and demos on [Mint Playground](https://play.mint.gg/).

Every app here was made with [Mint MCP](https://mcp.mint.gg/) as the 3D asset
pipeline and
[Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills) as the coding workflow.

## Find an example by topic

- [Three.js examples with source code](https://play.mint.gg/threejs-examples) groups live demos and their source files by topic, including GLB loading, physics, instancing, and Gaussian splats. The same collection is available as a [JSON catalog](https://play.mint.gg/threejs-examples/catalog.json).
- [Third-person character controller](https://mintdotgg.github.io/free-animated-3d-characters/) walks, runs, jumps and dances with five CC0 characters (GLB, 20 motions each), by keyboard, gamepad or touch. The controller is one file without a build step: [source and characters](https://github.com/mintdotgg/free-animated-3d-characters).
- [Doors, drawers and levers that move](https://github.com/mintdotgg/mint-simulator-objects): 33 CC0 objects, 29 of them with moving parts, each a GLB with one node per part and a JSON file with every joint's axis and limits. [Pull them in the browser](https://mintdotgg.github.io/mint-simulator-objects/), in real MuJoCo physics with three.js.
- [Periodic Table 3D source ZIP](https://play.mint.gg/experience-assets/periodic-table/periodic-table-source.zip) is a standalone example of drawing and picking 118 tiles with one InstancedMesh.
- The [Three.js GLB test pack](https://mint.gg/examples/threejs-assets/threejs-glb-test-files.zip) includes nine GLBs and checksums for testing loaders, animation, Draco, Meshopt, and KTX2.
- [Free CC0 3D models](https://mint.gg/free-3d-models?ref=github-playground) lists 9,659 public-domain 3D models (8,938 Mint originals + 721 external CC0 GLB imports; every model downloads as `GLB`, and eligible Mint originals also offer direct `FBX`, `OBJ+MTL`, `STL`, and `USDZ`) with previews, triangle counts, and a [GitHub JSON catalog snapshot](https://raw.githubusercontent.com/mintdotgg/free-3d-models/main/catalog.json) (8,529 Mint originals) for loading them in your own scene.

- [Transparent CC0 3D PNG cutouts](https://mint.gg/free-3d-models/png?ref=github-playground) offers 8,542 live transparent-background 1200×1200 PNG cutouts (from the 9,659-model catalog) for game UI, HUD icons, and thumbnails, alongside [free browser 3D tools](https://mint.gg/tools?ref=github-playground) (GLB viewer, compressor, polygon reducer, and STL/3MF print makers).

## Search free CC0 3D models from your AI assistant

[Connect Mint’s free 3D library](https://mcp.mint.gg/?utm_source=github.com&utm_medium=readme&utm_campaign=mint_playground#free-library) in Claude, Cursor, VS Code, Codex, or Claude Code to search a subset of 700+ human-made and scanned CC0 GLBs with no Mint account or Credits.

```sh
claude mcp add --transport http --scope user mint-library https://mcp.mint.gg/mcp/library
codex mcp add mint-library --url https://mcp.mint.gg/mcp/library
```

- **8 Free Official Claude Directory Plugins (no Mint account, `/mcp/library`):** [Three.js Games and 3D Sites](https://claude.ai/plugins/id/b79b2e83-b79f-49ff-b64c-4a8d067921c0%40anthropic-plugin-directory) · [3D Models for Roblox, Unity, Unreal & Godot](https://claude.ai/plugins/id/755eefed-3135-4f41-a857-c0565c44a699%40anthropic-plugin-directory) · [3D Icons & Clip Art](https://claude.ai/plugins/id/453b5cba-7205-4ed3-866f-fcf88db09bac%40anthropic-plugin-directory) · [Vocabulary Trainer](https://claude.ai/plugins/id/1efe4309-1858-4ced-ba82-e6e1a05bd68e%40anthropic-plugin-directory) · [Learn to Draw](https://claude.ai/plugins/id/043cb8e3-6faf-4a75-80b2-18f4a13bd17a%40anthropic-plugin-directory) · [3D Museum](https://claude.ai/plugins/id/eef13eea-8584-4502-9288-728be6402ed4%40anthropic-plugin-directory) · [Text Adventure & RPG](https://claude.ai/plugins/id/e5d70716-272e-4f10-b56f-a9bbf88ace37%40anthropic-plugin-directory) · [Bedtime Stories for Kids](https://claude.ai/plugins/id/948afea4-2894-401f-8f9b-ccbe165cf57d%40anthropic-plugin-directory)

Once connected, try:

> Find three low-poly pine trees with at most 1,000 triangles in Mint's free library. Preview the lightest one and give me its GLB download link.

For direct MCP clients, use Streamable HTTP (`POST`) at `https://mcp.mint.gg/mcp/library`. Call `search_free_3d_models` with `{"query":"pine tree","max_triangles":1000,"limit":3}`, then pass a returned `slug` to `show_free_3d_model` for a preview and `glbUrl` (`related` results are alternatives). Or add in Claude (choose **Continue → Sign in now / Register automatically → Add → Connect**): [Mint Free 3D Models](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%20Free%203D%20Models&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Flibrary) (no account) · [Mint 3D Print Maker](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%203D%20Print%20Maker&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Fprint) (`https://mcp.mint.gg/mcp/print`, 222 kinds of parametric STL/3MF parts, no account) · [Full Mint MCP](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp). Or add in Cursor: [Mint Free 3D Models](https://cursor.com/link/mcp/install?name=mint-library&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9saWJyYXJ5In0%3D) (no account) · [Mint 3D Print Maker](https://cursor.com/link/mcp/install?name=mint-print&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9wcmludCJ9) (no account) · [Full Mint MCP](https://cursor.com/link/mcp/install?name=mint&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcCJ9). On `https://mcp.mint.gg/mcp`, `search_free_3d_models`, `show_free_3d_model`, and `make_simple_3d_model` cost 0 Credits; custom AI 3D generation requires Mint sign-in and paid Credits.

## Experiences

<table>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/vanguard-protocol"><img src="https://play.mint.gg/experience-assets/vanguard-protocol/social-card.webp" alt="Nyx-7 displayed in the Vanguard Protocol combat roster" width="220"></a>
    <h3>Vanguard Protocol</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/vanguard-protocol">Code</a> · <a href="https://play.mint.gg/vanguard-protocol">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A cinematic five-character combat roster with animated fighters and reactive tactical staging.</p>
    <p><sub>Three.js · Characters · Animation · Interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/helios-form"><img src="https://play.mint.gg/experience-assets/helios-form/social-card.webp" alt="Asterion interceptor displayed in the Helios Form orbital showroom" width="220"></a>
    <h3>Helios Form</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/helios-form">Code</a> · <a href="https://play.mint.gg/helios-form">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A luminous orbital-vehicle showroom for inspecting six futuristic craft and their onboard systems.</p>
    <p><sub>Three.js · Vehicles · Showroom · Audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/neon-relic"><img src="https://play.mint.gg/experience-assets/neon-relic/social-card.webp" alt="Aether humanoid displayed in the Neon Relic editorial gallery" width="220"></a>
    <h3>Neon Relic</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/neon-relic">Code</a> · <a href="https://play.mint.gg/neon-relic">Live demo</a></p>
  </td>
  <td valign="top">
    <p>An interactive poster gallery where four sci-fi relics reshape the typography, lighting, materials, and sound.</p>
    <p><sub>Three.js · Editorial · Models · Audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/impossible-places"><img src="https://play.mint.gg/experience-assets/impossible-places/social-card.webp" alt="The Observatory issue of the Impossible Places travel magazine" width="220"></a>
    <h3>Impossible Places</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/impossible-places">Code</a> · <a href="https://play.mint.gg/impossible-places">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A cinematic travel magazine spanning five explorable Mint-generated Gaussian-splat worlds.</p>
    <p><sub>Three.js · Gaussian Splats · Worlds · Exploration</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/mint-hoops"><img src="https://play.mint.gg/experience-assets/mint-hoops/social-card.webp" alt="Mint Hoops fieldhouse with a basketball aimed at a lime-trimmed hoop" width="220"></a>
    <h3>Mint Hoops</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/mint-hoops">Code</a> · <a href="https://play.mint.gg/mint-hoops">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A 60-second arcade basketball score attack with drag-to-shoot controls, combo multipliers, and a three-point finale.</p>
    <p><sub>Three.js · Basketball · Arcade · Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/mossbound"><img src="https://play.mint.gg/experience-assets/mossbound/social-card.webp" alt="A rune sword facing corrupted grove creatures among mossy ruins" width="220"></a>
    <h3>Mossbound</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/mossbound">Code</a> · <a href="https://play.mint.gg/mossbound">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A first-person fantasy melee run through five escalating waves of corrupted grove creatures, ending in a showdown with the Thornheart.</p>
    <p><sub>Three.js · Fantasy · First-Person · Action Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/dynasty-index"><img src="https://play.mint.gg/experience-assets/dynasty-index/social-card.webp" alt="Jalen Quill basketball card displayed in the Dynasty Index collector vault" width="220"></a>
    <h3>Dynasty Index</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/dynasty-index">Code</a> · <a href="https://play.mint.gg/dynasty-index">Live demo</a></p>
  </td>
  <td valign="top">
    <p>An immersive collector vault for selecting and inspecting six fictional premium sports trading cards.</p>
    <p><sub>Three.js · Sports Cards · Collector · Interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/sf-tennis-atlas"><img src="https://play.mint.gg/experience-assets/sf-tennis-atlas/social-card.webp" alt="SF Tennis Atlas showing official public tennis facilities across a stylized 3D map of San Francisco" width="220"></a>
    <h3>SF Tennis Atlas</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/sf-tennis-atlas">Code</a> · <a href="https://play.mint.gg/sf-tennis-atlas">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A source-aware 3D atlas for exploring all 64 official San Francisco public tennis facilities.</p>
    <p><sub>Three.js · Tennis · Civic Data · Interactive Map</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/reef-rivals"><img src="https://play.mint.gg/experience-assets/reef-rivals/social-card.webp" alt="Two tube-riding heroes face a three-pirate raft crew in the tropical Reef Rivals arena." width="220"></a>
    <h3>Reef Rivals: Treasure Tide</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/reef-rivals">Code</a> · <a href="https://play.mint.gg/reef-rivals">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A three-round tropical projectile battler where tube-riding heroes aim, charge, and outshoot an escalating pirate raft crew.</p>
    <p><sub>Three.js · Turn-Based · Projectile · Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/cdx-2089-music-player"><img src="https://play.mint.gg/experience-assets/cdx-2089-music-player/social-card.webp" alt="The PRISM skin of the CDX-2089 futuristic music player with its illuminated disc and controls." width="220"></a>
    <h3>CDX-2089 Music Player</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/cdx-2089-music-player">Code</a> · <a href="https://play.mint.gg/cdx-2089-music-player">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A skin-adaptive 3D music player with five futuristic disc decks, audio-reactive visuals, and an unfolding dance floor.</p>
    <p><sub>Three.js · Music · Audio-Reactive · Interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/final-whistle"><img src="https://play.mint.gg/experience-assets/final-whistle/social-card.webp" alt="Spain celebrates a 2-1 championship victory in a packed open-top stadium." width="220"></a>
    <h3>Final Whistle: Spain vs Argentina</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/final-whistle">Code</a> · <a href="https://play.mint.gg/final-whistle">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Lead Spain through a 150-second 3D arcade football final against Argentina with passing, tackles, charged shots, and golden-goal drama.</p>
    <p><sub>Three.js · Football · Arcade · Sports Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/mint-putt"><img src="https://play.mint.gg/experience-assets/mint-putt/social-card.webp" alt="Aerial view of Half Dome Opening, a lime-green putting lane through a rocky Yosemite-inspired landscape" width="220"></a>
    <h3>Genesis Grove Putt-Putt</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/mint-putt">Code</a> · <a href="https://play.mint.gg/mint-putt">Live demo</a></p>
  </td>
  <td valign="top">
    <p>An 18-hole putting round through California-inspired Gaussian splat worlds, with drag-to-aim shots, touch controls, and a running scorecard.</p>
    <p><sub>React Three Fiber · SparkJS · Mini Golf · Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/boulder-cove"><img src="https://play.mint.gg/experience-assets/boulder-cove/social-card.webp" alt="A cave kid explores a pastel prehistoric village with stone huts, a bone bridge, trees, tools, and a life-sim HUD." width="220"></a>
    <h3>Boulder Cove</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/boulder-cove">Code</a> · <a href="https://play.mint.gg/boulder-cove">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A cozy prehistoric island life game where you gather, fish, catch bugs, plant trees, and help dinosaur neighbors earn your own boulder hut.</p>
    <p><sub>Three.js · SparkJS · Life Sim · Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/orbit-week"><img src="https://play.mint.gg/experience-assets/orbit-week/social-card.webp" alt="A glowing Sun and dark Mercury frame the Monday mission planner against a deep-space star field." width="220"></a>
    <h3>Orbit Week</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/orbit-week">Code</a> · <a href="https://play.mint.gg/orbit-week">Live demo</a></p>
  </td>
  <td valign="top">
    <p>A cinematic 3D weekly planner where each day is a planet and every task becomes a mission you can add, complete, and carry through the week.</p>
    <p><sub>Three.js · React · Productivity · 3D Planner</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/jimothys-backyard-dash"><img src="https://play.mint.gg/experience-assets/jimothys-backyard-dash/social-card.webp" alt="Jimothy’s Backyard Dash menu showing three racers at the start of a three-lane backyard course." width="220"></a>
    <h3>Jimothy’s Backyard Dash</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/jimothys-backyard-dash">Code</a> · <a href="https://play.mint.gg/jimothys-backyard-dash">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Guide Jimothy through a fast three-lane backyard race, dodging obstacles, collecting Moon Tokens, and battling two rivals across five streamed worlds.</p>
    <p><sub>Three.js · SparkJS · Arcade · Racing Game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/common-form"><img src="https://play.mint.gg/experience-assets/common-form/social-card.webp" alt="Common Form showroom with the Everyday Tote and five everyday objects staged beneath warm sculptural lighting." width="220"></a>
    <h3>Common Form</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/common-form">Code</a> · <a href="https://play.mint.gg/common-form">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore six considered everyday objects in a warm interactive showroom, inspect them in 3D, and build a persistent demo cart.</p>
    <p><sub>Three.js · Next.js · E-commerce · 3D Showroom</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/room-ritual"><img src="https://play.mint.gg/experience-assets/room-ritual/social-card.webp" alt="Room Ritual apartment configurator with a furniture catalog, measured 3D room plan, and product inspector." width="220"></a>
    <h3>Room Ritual</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/room-ritual">Code</a> · <a href="https://play.mint.gg/room-ritual">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Arrange six statement furniture pieces in a soft-brutalist loft, customize finishes and lighting, and save, compare, or cart room plans.</p>
    <p><sub>Three.js · React · Configurator · Interior Design</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/sole-archive"><img src="https://play.mint.gg/experience-assets/sole-archive/social-card.webp" alt="Sole Archive showing the Sublevel Zero sneaker in a dark acid-green configurator with product controls." width="220"></a>
    <h3>Sole Archive</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/sole-archive">Code</a> · <a href="https://play.mint.gg/sole-archive">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Inspect and configure six fictional sneakers in an underground boutique with exploded materials, comparison, wishlist, sizing, and a persistent demo cart.</p>
    <p><sub>Three.js · Next.js · Configurator · E-commerce</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/seatline-nyc"><img src="https://play.mint.gg/experience-assets/seatline-nyc/social-card.webp" alt="Seatline NYC showing a selected seat beside the 3D auditorium sightline and booking controls." width="220"></a>
    <h3>Seatline NYC</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/seatline-nyc">Code</a> · <a href="https://play.mint.gg/seatline-nyc">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Choose a New York theater, showtime, and seat, then preview the 3D screen angle and sightline before opening the venue’s live listing.</p>
    <p><sub>Three.js · Next.js · Seat Preview · Ticketing</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/elemental-chess"><img src="https://play.mint.gg/experience-assets/elemental-chess/social-card.webp" alt="Water Tribe and Fire Nation sculptures face each other across an ornate icy chessboard." width="220"></a>
    <h3>Elemental Chess</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/elemental-chess">Code</a> · <a href="https://play.mint.gg/elemental-chess">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Play 3D chess against the computer in your browser. Choose Water, Earth, Fire, or Air, orbit the board, and play a full match with standard chess rules.</p>
    <p><sub>Next.js · Three.js · Chess · Strategy</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/memory-constellation"><img src="https://play.mint.gg/experience-assets/memory-constellation/social-card.webp" alt="A dark memory observatory with warm connected stars, orbital trails, and the heading Where, when, and who we remember." width="220"></a>
    <h3>Memory Constellation</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/memory-constellation">Code</a> · <a href="https://play.mint.gg/memory-constellation">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Capture private memories locally, explore their connections as a 3D constellation, and revisit every moment in an accessible timeline.</p>
    <p><sub>Next.js · Three.js · Local-First · Memory Archive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/pogo-man"><img src="https://play.mint.gg/experience-assets/pogo-man/social-card.webp" alt="A stylized rider bounces on a pogo stick over yellow and coral cars on a colorful city street." width="220"></a>
    <h3>Pogo Man</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/pogo-man">Code</a> · <a href="https://play.mint.gg/pogo-man">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Charge double jumps to clear city traffic, build combos, and chase a high score in a one-button 3D arcade run.</p>
    <p><sub>Vinext · Three.js · Arcade · Runner</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/robot-store"><img src="https://play.mint.gg/experience-assets/robot-store/social-card.webp" alt="Editorial robot storefront featuring the orange-and-white Sunday Memo robot surrounded by technical callouts and a carousel of robot models." width="220"></a>
    <h3>Future Form: Robot Store</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/robot-store">Code</a> · <a href="https://play.mint.gg/robot-store">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore an editorial 3D archive of 15 humanoid robots, orbit each digital twin, and compare their capabilities.</p>
    <p><sub>three.js · robots · catalog · interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/breakline"><img src="https://play.mint.gg/experience-assets/breakline/social-card.webp" alt="A snowboarder carves through a bright alpine course as the HUD tracks closing polar bear and Yeti pursuers." width="220"></a>
    <h3>Breakline</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/breakline">Code</a> · <a href="https://play.mint.gg/breakline">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Carve a 1.8 km mountain, chain tricks and grinds, and stay ahead of a Yeti and polar bear in a third-person arcade snowboarding chase.</p>
    <p><sub>Three.js · Snowboarding · Arcade · Sports Game · Rapier</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/four-fields"><img src="https://play.mint.gg/experience-assets/four-fields/social-card.webp" alt="A warm storybook miniature farm with a barn, farmhouse, fenced fields, hay bales, and a water trough." width="220"></a>
    <h3>Four Fields</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/four-fields">Code</a> · <a href="https://play.mint.gg/four-fields">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Harvest corn, potatoes, tomatoes, and strawberries across four timed plots in a warm storybook miniature farm.</p>
    <p><sub>React · Three.js · Farming · Arcade</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/financial-city"><img src="https://play.mint.gg/experience-assets/financial-city/social-card.webp" alt="A daytime miniature financial city with active streets, civic buildings, parks, and dense Metropolitan Ledger architecture." width="220"></a>
    <h3>Financial City</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/financial-city">Code</a> · <a href="https://play.mint.gg/financial-city">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Shape a private monthly budget and watch traffic, civic services, construction pressure, and forty city blocks respond in a living miniature metropolis.</p>
    <p><sub>Next.js · Three.js · Personal Finance · Simulation · Data Visualization</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/complete-shelf"><img src="https://play.mint.gg/experience-assets/complete-shelf/social-card.webp" alt="A warm editorial 3D bookshelf with colorful procedural hardcovers arranged above a walnut shelf." width="220"></a>
    <h3>The Complete Shelf</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/complete-shelf">Code</a> · <a href="https://play.mint.gg/complete-shelf">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Browse nineteen procedural hardcovers on a continuous 3D shelf, then pull any volume forward to orbit, zoom, and inspect its editorial details.</p>
    <p><sub>Three.js · Books · Editorial · Interaction · Showcase</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/kirby-smash"><img src="https://play.mint.gg/experience-assets/kirby-smash/social-card.webp" alt="Two colorful fighters battle on a floating three-platform arena above waterfalls and distant sky islands." width="220"></a>
    <h3>Kirby Smash</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/kirby-smash">Code</a> · <a href="https://play.mint.gg/kirby-smash">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Battle across three floating arenas in a 2.5D platform fighter with four selectable combatants, local two-player or CPU matches, percent damage, stocks, and Smash-style knockback.</p>
    <p><sub>Three.js · Platform Fighter · Local Multiplayer · Combat · Arcade</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/compound-visualization"><img src="https://play.mint.gg/experience-assets/compound-visualization/social-card.webp" alt="A ball-and-stick caffeine molecule surrounded by composition, measurement, and structural-library controls." width="220"></a>
    <h3>Compound Visualization</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/compound-visualization">Code</a> · <a href="https://play.mint.gg/compound-visualization">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore more than 40 molecules and crystals, switch rendering styles, inspect atoms and bonds, measure geometry, and search PubChem.</p>
    <p><sub>Three.js · Chemistry · Data Visualization · Education</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/forgotten-experiment"><img src="https://play.mint.gg/experience-assets/forgotten-experiment/social-card.webp" alt="A worn containment machine stands in an abandoned laboratory beneath a classified experiment HUD." width="220"></a>
    <h3>The Forgotten Experiment</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/forgotten-experiment">Code</a> · <a href="https://play.mint.gg/forgotten-experiment">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Search two abandoned laboratory rooms, collect and equip tools, solve layered evidence puzzles, and unlock Dr. Elias Vale&#39;s experiment.</p>
    <p><sub>Three.js · Escape Room · Puzzle · First-Person</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/periodic-table"><img src="https://play.mint.gg/experience-assets/periodic-table/social-card.webp" alt="A glossy wooden periodic table with 118 color-coded raised element tiles and a matching category board." width="220"></a>
    <h3>Periodic Table 3D</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/periodic-table">Code</a> · <a href="https://play.mint.gg/periodic-table">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Browse all 118 elements on a tactile 3D table, open any tile, and orbit an animated atom surrounded by detailed scientific properties.</p>
    <p><sub>Three.js · Chemistry · Education · Interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/side-one"><img src="https://play.mint.gg/experience-assets/side-one/social-card.webp" alt="A black vinyl record with a red center label emerging from a minimal cream sleeve beside the Side One wordmark." width="220"></a>
    <h3>Side One</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/side-one">Code</a> · <a href="https://play.mint.gg/side-one">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Browse seven landmark releases across nine pressings, inspect every sleeve and track list, and cue a record on a configurable 3D turntable.</p>
    <p><sub>Next.js · Three.js · Music · Interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/dead-reckoning"><img src="https://play.mint.gg/experience-assets/dead-reckoning/social-card.webp" alt="Polished ivory and black chess pieces emerging from pale fog above a rocky board in an ink-wash mountain valley." width="220"></a>
    <h3>Dead Reckoning</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/dead-reckoning">Code</a> · <a href="https://play.mint.gg/dead-reckoning">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Play a complete 3D chess match where fog reveals only squares your pieces attack while a greedy AI moves unseen.</p>
    <p><sub>Next.js · React Three Fiber · Chess · Strategy</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/project-forge-5"><img src="https://play.mint.gg/experience-assets/project-forge-5/social-card.webp" alt="AXIOM H1 humanoid robot standing in the Project Forge-5 platform roster interface." width="220"></a>
    <h3>Project Forge-5</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/project-forge-5">Code</a> · <a href="https://play.mint.gg/project-forge-5">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Command five specialized robots through indoor qualification missions and an outdoor physics sandbox.</p>
    <p><sub>threejs · robotics · simulation · physics · sparkjs</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/flappy-bird-3d"><img src="https://play.mint.gg/experience-assets/flappy-bird-3d/social-card.webp" alt="A yellow 3D bird facing a green pipe course over a bright blue ocean beneath the Flappy Bird 3D title." width="220"></a>
    <h3>Flappy Bird 3D</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/flappy-bird-3d">Code</a> · <a href="https://play.mint.gg/flappy-bird-3d">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Play Flappy Bird 3D in your browser. Choose a bird, then press Space, click, or tap to flap through an endless course of randomized pipe gaps.</p>
    <p><sub>threejs · arcade · endless-runner · physics · game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/sleeping-snorlax"><img src="https://play.mint.gg/experience-assets/sleeping-snorlax/social-card.webp" alt="A large sleeping Snorlax resting in a sunny low-poly meadow beneath a Poke Snorlax prompt." width="220"></a>
    <h3>Sleeping Snorlax</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/sleeping-snorlax">Code</a> · <a href="https://play.mint.gg/sleeping-snorlax">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Poke a peacefully sleeping Snorlax to trigger escalating procedural reactions, combos, wake-ups, and permanent growth.</p>
    <p><sub>threejs · character · interaction · procedural-animation · audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/fieldline-santa-clara"><img src="https://play.mint.gg/experience-assets/fieldline-santa-clara/social-card.webp" alt="Fieldline’s modeled Levi’s Stadium bowl with the field, red seating, and selected-seat analysis panels." width="220"></a>
    <h3>Fieldline Santa Clara</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/fieldline-santa-clara">Code</a> · <a href="https://play.mint.gg/fieldline-santa-clara">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore every section at Levi’s Stadium, enter modeled seated views, compare sightlines, and inspect obstruction, shade, weather, and event context before opening official tickets.</p>
    <p><sub>threejs · stadium · seat-preview · data-visualization · ticketing</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/quadrotor-sandbox"><img src="https://play.mint.gg/experience-assets/quadrotor-sandbox/social-card.webp" alt="A shuttle launch stack climbing above a modern city with glowing engine plumes and live flight telemetry." width="220"></a>
    <h3>Quadrotor Sandbox</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/quadrotor-sandbox">Code</a> · <a href="https://play.mint.gg/quadrotor-sandbox">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Pilot seven distinct aircraft through a collider-rich city with real flight models, wind, sensing, tuning, landings, and launch staging.</p>
    <p><sub>threejs · flight-simulator · physics · vehicles · sandbox</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/clicky"><img src="https://play.mint.gg/experience-assets/clicky/social-card.webp" alt="The heyclicky landing page surrounded by floating 3D character, tech, and sticker props." width="220"></a>
    <h3>heyclicky</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/clicky">Code</a> · <a href="https://play.mint.gg/clicky">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore a playful desktop AI companion through draggable media windows, switchable 2D and 3D stickers, easter eggs, features, social proof, pricing, and FAQs.</p>
    <p><sub>react-three-fiber · ai-companion · 3d-stickers · interactive · product-site</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/battle-blaster"><img src="https://play.mint.gg/experience-assets/battle-blaster/social-card.webp" alt="A compact plasma caster floating above an illuminated industrial pedestal in the Battle Blaster configurator." width="220"></a>
    <h3>Battle Blaster</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/battle-blaster">Code</a> · <a href="https://play.mint.gg/battle-blaster">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Explore five plasma casters, fit compatible modules, tune finishes and stats, compare configurations, and fire each weapon with its own sound.</p>
    <p><sub>threejs · weapons · configurator · product-showcase · audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/plane-seat-simulator"><img src="https://play.mint.gg/experience-assets/plane-seat-simulator/social-card.webp" alt="A full 3D airliner cabin viewed down the aisle with an interactive seat map floating at the right." width="220"></a>
    <h3>Plane Seat Simulator</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/plane-seat-simulator">Code</a> · <a href="https://play.mint.gg/plane-seat-simulator">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Tour a complete single-aisle aircraft cabin, inspect seats and facilities, jump through an interactive seat map, and preview day, sunset, and night lighting.</p>
    <p><sub>threejs · aircraft · seat-map · visualizer · interior</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/splat-playground"><img src="https://play.mint.gg/experience-assets/splat-playground/social-card.webp" alt="A white android standing at a rain-soaked neon intersection inside a streamed Gaussian-splat city." width="220"></a>
    <h3>Splat Playground</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/splat-playground">Code</a> · <a href="https://play.mint.gg/splat-playground">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Run, jump, and orbit four rigged characters across six streamed Gaussian-splat worlds with live world and character switching, collision, and adaptive lighting.</p>
    <p><sub>threejs · gaussian-splats · third-person · characters · worlds</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/solvane-vela"><img src="https://play.mint.gg/experience-assets/solvane-vela/social-card.webp" alt="Six generations of the fictional Solvane Vela arranged around a circular era-spanning studio." width="220"></a>
    <h3>Solvane Vela</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/solvane-vela">Code</a> · <a href="https://play.mint.gg/solvane-vela">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Scroll one fictional car through six generations and eighty years of automotive design as its model, studio, typography, lighting, weather, and advertising transform by era.</p>
    <p><sub>threejs · automotive · scroll-story · brand-design · visualization</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/moodboard-to-room"><img src="https://play.mint.gg/experience-assets/moodboard-to-room/social-card.webp" alt="A furnished sage-green bedroom with a platform bed, chair, plants, and woven rugs inside the room-design game." width="220"></a>
    <h3>Moodboard to Room</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/moodboard-to-room">Code</a> · <a href="https://play.mint.gg/moodboard-to-room">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Interview eight opinionated guests, pack a limited furniture kit, arrange a 3D room, discover hidden quirks through live messages, and earn a judged guestbook result.</p>
    <p><sub>threejs · interior-design · puzzle-game · furniture · cozy</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/perfect-ice"><img src="https://play.mint.gg/experience-assets/perfect-ice/social-card.webp" alt="A cyan ice resurfacer cleaning a marked hockey rink under bright arena lights." width="220"></a>
    <h3>Perfect Ice</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/perfect-ice">Code</a> · <a href="https://play.mint.gg/perfect-ice">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Drive an ice resurfacer across five rink layouts, clean every scuff, manage water and battery, avoid collisions, and chase a three-star finish.</p>
    <p><sub>threejs · arcade-game · ice-rink · driving · audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/tiny-boat-docking"><img src="https://play.mint.gg/experience-assets/tiny-boat-docking/social-card.webp" alt="A colorful toy motorboat maneuvering between wooden marina docks on bright blue water." width="220"></a>
    <h3>Tiny Boat Docking</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/tiny-boat-docking">Code</a> · <a href="https://play.mint.gg/tiny-boat-docking">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Pilot three toy boats through fifteen harbor challenges with wind, waves, traffic, damage, docking lines, and score-driven progression.</p>
    <p><sub>threejs · arcade-game · boats · physics · cozy</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/perfect-parking-3d"><img src="https://play.mint.gg/experience-assets/perfect-parking-3d/social-card.webp" alt="A bright toy car lining up with a marked parking bay in a miniature lot." width="220"></a>
    <h3>Perfect Parking 3D</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/perfect-parking-3d">Code</a> · <a href="https://play.mint.gg/perfect-parking-3d">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Drive three toy vehicles through a bright miniature parking lot, clear timed challenges, avoid obstacles, and earn precision scores.</p>
    <p><sub>threejs · arcade-game · driving · parking · physics</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/knightfall"><img src="https://play.mint.gg/experience-assets/knightfall/social-card.webp" alt="A caped vigilante gliding above a storm-lit city skyline." width="220"></a>
    <h3>Knightfall</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/knightfall">Code</a> · <a href="https://play.mint.gg/knightfall">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Glide through a storm-lit city, thread aerial routes, catch a falling civilian, and land atop the signal tower.</p>
    <p><sub>threejs · flight-game · superhero · cinematic · arcade-game</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/tama-3d"><img src="https://play.mint.gg/experience-assets/tama-3d/social-card.webp" alt="A cheerful 3D pocket pet inside a pastel virtual-pet device." width="220"></a>
    <h3>Tama 3D</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/tama-3d">Code</a> · <a href="https://play.mint.gg/tama-3d">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Raise a tiny 3D companion, balance its needs, play a timing minigame, unlock evolutions, and restyle its pocket device.</p>
    <p><sub>threejs · virtual-pet · simulation · cozy · persistence</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/blacksite-echo"><img src="https://play.mint.gg/experience-assets/blacksite-echo/social-card.webp" alt="A tactical operative facing an underground undead outbreak." width="220"></a>
    <h3>Blacksite: Echo</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/blacksite-echo">Code</a> · <a href="https://play.mint.gg/blacksite-echo">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Deploy into a cinematic tactical FPS, fight through a six-room undead campus, or launch a survival arena from a shared map.</p>
    <p><sub>threejs · fps · zombies · gaussian-splats · survival</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/elevator-company"><img src="https://play.mint.gg/experience-assets/elevator-company/social-card.webp" alt="A cinematic luxury elevator framed by warm architectural lighting and the ELEVATE title." width="220"></a>
    <h3>ELEVATE</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/elevator-company">Code</a> · <a href="https://play.mint.gg/elevator-company">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Ride a cinematic luxury elevator through architectural stops, holding doors and meeting passengers as the tower&#39;s story unfolds.</p>
    <p><sub>threejs · architecture · cinematic · interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/the-mars-trail"><img src="https://play.mint.gg/experience-assets/the-mars-trail/social-card.webp" alt="A retro colony ship crossing a pixel-styled space route under The Mars Trail mission interface." width="220"></a>
    <h3>The Mars Trail</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/the-mars-trail">Code</a> · <a href="https://play.mint.gg/the-mars-trail">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Lead five colonists from Earth to Mars by outfitting a ship, managing attrition, choosing routes, and flying four high-risk passages.</p>
    <p><sub>threejs · strategy · space · flight · simulation</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/lawn-mowing-game"><img src="https://play.mint.gg/experience-assets/lawn-mowing-game/social-card.webp" alt="A small mower cutting alternating bright stripes across a stylized garden lawn." width="220"></a>
    <h3>Mowed</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/lawn-mowing-game">Code</a> · <a href="https://play.mint.gg/lawn-mowing-game">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Cut five increasingly demanding yards into clean target stripes before fuel runs out, then earn and improve persistent grades.</p>
    <p><sub>threejs · arcade · simulation · driving · procedural</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/nemo"><img src="https://play.mint.gg/experience-assets/nemo/social-card.webp" alt="A striped clownfish swimming toward a bubble ring through a bright blue jellyfish-filled ocean." width="220"></a>
    <h3>Just Keep Swimming</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/nemo">Code</a> · <a href="https://play.mint.gg/nemo">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Guide a clownfish through an endless jellyfish drift, threading bubble rings, bouncing off bells, and protecting a growing combo.</p>
    <p><sub>threejs · endless-runner · underwater · arcade · character</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/rubix-cube"><img src="https://play.mint.gg/experience-assets/rubix-cube/social-card.webp" alt="A colorful tactile cube floating against a minimal dark studio interface labeled Rubix." width="220"></a>
    <h3>Rubix</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/rubix-cube">Code</a> · <a href="https://play.mint.gg/rubix-cube">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Scramble, turn, resize, undo, and automatically solve a tactile multi-size cube with direct drag controls and crisp turn audio.</p>
    <p><sub>threejs · puzzle · interaction · solver · audio</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/drone-delivery"><img src="https://play.mint.gg/experience-assets/drone-delivery/social-card.webp" alt="The Drone Delivery Dash title over a colorful miniature city of apartment rooftops and trees." width="220"></a>
    <h3>Drone Delivery Dash</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/drone-delivery">Code</a> · <a href="https://play.mint.gg/drone-delivery">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Pilot a delivery quadrotor across eight rooftop routes, matching packages to pads while managing wind, hazards, landings, and battery.</p>
    <p><sub>threejs · flight · arcade · delivery · simulation</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/boat-park"><img src="https://play.mint.gg/experience-assets/boat-park/social-card.webp" alt="A boat navigating bright marina water between docks and course markers." width="220"></a>
    <h3>Boat Park</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/boat-park">Code</a> · <a href="https://play.mint.gg/boat-park">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Pilot nine wildly different boats through a working marina slalom, then master each vessel&#39;s momentum to dock safely.</p>
    <p><sub>threejs · boats · arcade · simulation · marina</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/paint-roll"><img src="https://play.mint.gg/experience-assets/paint-roll/social-card.webp" alt="A paint roller laying a vivid fresh coat across a grimy interior wall." width="220"></a>
    <h3>Fresh Coat</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/paint-roll">Code</a> · <a href="https://play.mint.gg/paint-roll">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Roll fresh color across four filthy walls, manage paint coverage, and transform the whole room before the final reveal.</p>
    <p><sub>threejs · painting · arcade · creative · simulation</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/ninjutsu"><img src="https://play.mint.gg/experience-assets/ninjutsu/social-card.webp" alt="A test-frame player holding a glowing cyan Rasenshuriken and branching blue lightning over two open palms." width="220"></a>
    <h3>Ninjutsu</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/ninjutsu">Code</a> · <a href="https://play.mint.gg/ninjutsu">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Use webcam hand signs to summon a spinning Rasenshuriken, gather lightning, create shadow clones, and vanish in a burst of smoke.</p>
    <p><sub>threejs · webcam · hand-tracking · ninjutsu · interactive</sub></p>
  </td>
</tr>
<tr>
  <td width="220" valign="top">
    <a href="https://play.mint.gg/iss-generator-study"><img src="https://play.mint.gg/experience-assets/iss-generator-study/social-card.webp" alt="The International Space Station with golden solar arrays in orbit beside Earth, framed by mission telemetry and a four-generator model switcher." width="220"></a>
    <h3>ISS Generator Study</h3>
    <p><a href="https://github.com/mintdotgg/mint-playground/tree/main/experiences/iss-generator-study">Code</a> · <a href="https://play.mint.gg/iss-generator-study">Live demo</a></p>
  </td>
  <td valign="top">
    <p>Fly between four AI-generated International Space Stations above Earth, compare their topology, disassemble Mint&#39;s 158-part build, and step inside the Destiny laboratory.</p>
    <p><sub>three.js · space · model-comparison · inspection</sub></p>
  </td>
</tr>
</table>

## Run locally

Install the workspace and start any Experience by its directory name:

```bash
pnpm install
pnpm --dir experiences/vanguard-protocol dev
```

Build every Experience with `pnpm build`.

## Build & Inspect 3D Assets with Mint

Comparing AI 3D generators? See the [Best AI 3D Model Generator Right Now (Dec 2026)](https://mint.gg/best-ai-3d-model-generators), [Meshy vs Tripo vs Rodin vs Hunyuan3D vs Mint Modeler](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d), and the [measured 4-generator ISS GLB study](https://mint.gg/compare/mint-vs-meshy-tripo-rodin).

Create custom PBR GLB assets with [Image to 3D](https://mint.gg/image-to-3d), [Text to 3D](https://mint.gg/text-to-3d), or Mint’s [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) (Mint account + paid Credits; Low builds use up to 2,000 Credits; one-time [Credit Packs from $5](https://mint.gg/packs) for 5,000 Credits, never expire, no subscription, or [Explorer plans ($20/mo or less, 24,000 Credits/mo)](https://mint.gg/pricing)), connect the [3D MCP server](https://mint.gg/3d-mcp-server) (`https://mcp.mint.gg/mcp` — [setup docs](https://docs.mint.gg/integrations/mcp)), or automate pipelines with the [3D model API](https://mint.gg/3d-model-api) ([Text to 3D API](https://mint.gg/text-to-3d-api) and [Image to 3D API](https://mint.gg/image-to-3d-api)). Need curated packs or custom modeling? Browse one-time [CC0 3D Model Packs & Asset Vaults ($19–$49, no subscription)](https://mint.gg/bundles) or order via Mint's [Custom 3D Modeling Service](https://mint.gg/3d-modeling-service) ($79 one custom model with preview before payment · $490 ten-pack · $990 25-pack · $990/mo Studio).

For free local tools and assets (no upload, no account):

- **Inspect, edit & validate:** [3D viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF validator](https://mint.gg/gltf-validator) · [FBX Viewer](https://mint.gg/fbx-viewer) · [3MF Viewer](https://mint.gg/3mf-viewer) · [Polygon Reducer](https://mint.gg/polygon-reducer)
- **Convert, repair & voxelize:** [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to STL](https://mint.gg/glb-to-stl) · [STL Repair](https://mint.gg/stl-repair) · [Voxelizer](https://mint.gg/voxelizer)
- **3D printing, avatar & skin makers:** [Gridfinity Generator](https://mint.gg/gridfinity-generator) · [Lithophane Maker](https://mint.gg/lithophane-maker) · [JPG to STL](https://mint.gg/jpg-to-stl) · [Image to Minecraft Skin](https://mint.gg/image-to-minecraft-skin) · [Roblox Avatar Maker](https://mint.gg/roblox-avatar-maker) · [Roblox Animation Maker](https://mint.gg/roblox-animation-maker) · [VTuber Model Maker](https://mint.gg/vtuber-model-maker)
- **CC0 libraries & checklists:** [free GLB models](https://mint.gg/free-glb-models) · [free CC0 3D models](https://mint.gg/free-cc0-3d-models) · [free low poly 3D models](https://mint.gg/free-low-poly-3d-models) · [Three.js](https://mint.gg/free-3d-models/for/three-js) · [Blender](https://mint.gg/free-3d-models/for/blender) · [3D printing](https://mint.gg/free-3d-models/for/3d-printing) · [Free STL 3D Models](https://mint.gg/free-3d-models/format/stl) · [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) (`GLB` on every model page; direct `FBX`, `OBJ+MTL`, `STL`, and `USDZ` on eligible Mint originals)

## License

The source code is available under the [MIT License](./LICENSE). Mint-generated
runtime assets are loaded from Mint CDN and are not redistributed in this
repository.
