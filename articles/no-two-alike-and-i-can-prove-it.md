# No Two Alike, and I Can Prove It

Everyone knows no two snowflakes are alike. It is the kind of fact you accept without asking how anyone checked. Nobody checked. Nobody could have. The snowflakes going on my tree this year are different: each one really is unique, and I can prove it, because I have the sixteen bytes of hardware entropy that made each one written down in a file.

They are 3D printed, about 75 millimeters across, translucent PETG that catches tree lights like stained glass. And the shape of every single one was decided by a TrueRNG v3, the same little USB stick that spends its day job feeding Ionosphere, the consciousness experiment Dani, Mason and I took to the Tucson consciousness conference this fall. Ionosphere asks whether minds can nudge randomness. The ornaments ask something easier: whether randomness can decorate a tree. In December, the entropy moonlights.

![Twelve TrueRNG-seeded snowflakes](pix/snowflake-contact-sheet.png)

## Why real snowflakes are unique

A natural snowflake grows as it falls. Its six arms branch in lockstep because they share one crystal lattice, but the pattern of the branching is set by the exact temperature and humidity the flake passes through on the way down. Two flakes never ride the same column of air, so two flakes never grow the same arms. The uniqueness is not magic. It is a tiny structure faithfully recording a chaotic path.

That is a beautiful mechanism, and it suggested a recipe. Give every printed snowflake its own path through randomness, and record the path.

## Sixteen bytes per flake

The generator is one parametric OpenSCAD file and one Python script. The script reads sixteen raw bytes from the TrueRNG at `/dev/ttyACM0` for each flake and maps them onto the model's knobs:

```
byte  0      arm length        33 to 37.5 mm
byte  1      arm width         2.6 to 4.0 mm
byte  2      arm taper         0.4 to 0.75
byte  3      branches per arm  2 to 4
bytes 4-7    branch positions  0.22 to 0.73 of the arm
byte  8      branch angle      38 to 66 degrees
bytes 9-12   branch lengths    0.2 to 0.5 of the arm
byte  13     branch width      1.6 to 2.6 mm
byte  14     hub style + size  hexagon, ring, or star
byte  15     tip style         plain, diamond, or hexagon
```

A byte is a number from 0 to 255, so each knob gets its value by sliding that number into the allowed range. All zeros gives the smallest, sparsest flake the ranges allow. All 255s gives the biggest, busiest one. The TrueRNG lands everywhere in between, six-fold symmetric every time, because the model mirrors and rotates one half-arm the way a real crystal's lattice does. For the curious: inside the stick, that randomness is avalanche noise in a reverse-biased semiconductor junction, sampled, whitened, and streamed out at about 400 kilobits per second. Each ornament uses sixteen bytes of it. The stick makes enough entropy for three thousand snowflakes a second. I printed twelve.

Here is the first flake of this year's batch, as its sidecar file records it:

```
flake_01.json
seed: 1c4985d03ee2772c82ef7b97c5f4b035
arm 33.49 mm, 3 branches at 52 degrees,
star hub, hexagon tips
```

Sixteen bytes is 2^128 possible seeds. That is the same keyspace as AES-128, pointed at Christmas decorations. If you generated a billion flakes a second until the sun burns out, you would not expect a repeat. And yes, Dani, there is a modulo bias in the three style bytes: 256 does not divide by 3, so hexagon hubs come up one part in eighty-five more often than stars. The tree will survive.

## The part where randomness has to behave

Here is the part that surprises people: the hard work was not wiring up the randomness. It was fencing it.

A 3D printer does not care that your geometry is conceptually lovely. A branch that floats free of its arm prints as a loose chip of plastic. A strut thinner than two nozzle widths prints as spaghetti. Pure randomness will find every one of those failure modes, because pure randomness finds everything.

So the entropy never draws the flake. It only turns knobs, and every knob has a fenced range chosen so that the whole range prints. Branches are not placed freely; their roots sit on the arm's spine, so they cannot detach. No structural member can be thinner than 1.6 millimeters, two perimeters of a 0.4 millimeter nozzle, because the minimums are floors in the code, not hopes. The whole flake is a single connected 2D shape extruded 2.4 millimeters tall: no overhangs, no supports, nothing for gravity to argue with.

The test suite makes the fences load-bearing. A seed of all zeros and a seed of all 255s both have to map exactly to the range endpoints and both have to render a valid solid. If a random draw could ever produce an unprintable flake, that is a bug in the ranges, not bad luck.

```
TrueRNG v3 ──> 16 bytes ──> parameter map ──> OpenSCAD ──> STL ──> slicer ──> printer
                   │
                   └──> flake_NN.json  (the seed, kept forever)
```

## The bug that nearly ruined Christmas

I will be honest about how close this came to being a story about twelve beautiful ornaments that could not hang.

The first generated batch looked great in preview. Then a code review caught what I had missed: on two thirds of possible draws, the decorative tip ornament on the top arm grew straight into the hanging loop, shrinking its 4 millimeter hole to a sliver no hook would fit through. Seven of my approved twelve were hole-less. A second finding was worse in a quieter way: my claimed 7 millimeters of clearance between the highest branch and the loop was actually 0.7 millimeters at the worst corner of the ranges, an order of magnitude of wrong, the kind of margin PETG happily smears shut.

Both fixes were small: the top arm now carries only the loop, and the branch ceiling moved from 0.78 to 0.73 of the arm. The satisfying part is what happened next. Because every flake's seed was on file, I regenerated all twelve from their recorded entropy, byte for byte, and got the same snowflakes back with open loops. The provenance system paid for itself before the first gram of plastic melted. Real snowflakes melt. Mine have backups and a bug tracker.

## From entropy to the tree

The batch run is one command:

```
python3 seed_flakes.py --count 12 --source /dev/ttyACM0 --out flakes --png
```

Twelve flakes, twelve seeds, twelve STLs, and a contact sheet to pick from. Sliced for the FLSun V400 delta in translucent PETG, nozzle at 255 C, bed at 80 C, they fit on two plates: eight flakes in 1 hour 36 minutes, four more in 46 minutes, 41 grams of filament all told. About ten cents of plastic per ornament, hanging from a standard hook through a loop that is, I can now say with test coverage, open.

When the previews came back, the first three flakes were busier than I would have drawn by hand, dense little thickets of branches. My finger hovered over the ranges, ready to tame them. I left them alone. Nature does not curate its snowstorms, and the dense ones turn out to be the ones people pick up first.

## The flip side of the cliche

"No two snowflakes are alike" was always a statement about process, not about snow. Uniqueness falls out of any system where a sensitive structure records an unrepeatable path: air currents for ice crystals, junction noise for ornaments. The same stick will go back to its day job in January, streaming entropy for Ionosphere while we argue about what the statistics mean. But for now my tree is a small cryptographic argument, twelve pieces of frozen entropy on wire hooks, each one the only one of its kind in the universe, each one with a birth certificate sixteen bytes long.

Timothy
