# BAIeaux

An endless embroidery after the Bayeux Tapestry, in the Alps, that makes itself while you watch. Each war is followed by another one, always about something futile.

![The needle at work: finished wool on the left, the drawing on the right](screenshots/title.jpg)

*HIC MACHINA ACV PINGIT BELLVM QVOD NON FVIT*: here the machine embroiders a war that never happened.

| Over the Alps | The battle | Hares against snails |
|---|---|---|
| ![](screenshots/alps.jpg) | ![](screenshots/battle.jpg) | ![](screenshots/beasts.jpg) |

| The fleet | The dragon | Death | The lords discuss the matter | Peace, briefly |
|---|---|---|---|---|
| ![](screenshots/fleet.jpg) | ![](screenshots/dragon.jpg) | ![](screenshots/death.jpg) | ![](screenshots/parley.jpg) | ![](screenshots/peace.jpg) |

| Columbus discovers India | A goat wins the tournament, again | Angels come for a cow |
|---|---|---|
| ![](screenshots/columbus.jpg) | ![](screenshots/goat.jpg) | ![](screenshots/angels.jpg) |

## BAIeaux 2066

The same machine, the same cloth, a thousand years later. It now embroiders the war between people and machines, and does not say which side it is on.

![Neon thread on dark cloth: motorcycles, a drone and the needle at work](screenshots/2066-neon.jpg)

| The hacker, the troll and the mage | The siege of the data centre | The aliens |
|---|---|---|
| ![](screenshots/2066-job.jpg) | ![](screenshots/2066-siege.jpg) | ![](screenshots/2066-aliens.jpg) |

| The battle, in neon | The great lizard, in neon | Death, updated |
|---|---|---|
| ![](screenshots/2066-battle.jpg) | ![](screenshots/2066-lizard.jpg) | ![](screenshots/2066-death.jpg) |

| Like tears in rain | A meeting that could have been a letter | The toaster is God, in neon |
|---|---|---|
| ![](screenshots/2066-rain.jpg) | ![](screenshots/2066-meeting.jpg) | ![](screenshots/2066-toaster.jpg) |

A crew of people, elves and trolls on motorcycles meets an artificial intelligence with a logo for a coat of arms. The reasons have not improved: a password, a wifi signal, an update, a parking space, a charging cable, a cat, a pineapple pizza. Robot vacuum cleaners fight cats, the fleet is made of swan pedal boats, the cloud falls on somebody, a mechanical lizard the size of a hill eats the electricity, and sometimes two aliens come for a cow, followed by two agents in black who deny it.

**Neon** changes every thread from wool on linen to fluorescent thread on dark cloth, and back. Landini's notes are the same, played by synthesizers.

## Try it

Download `index.html` and `2066.html` into the same folder and open either one; each links to the other. Each is one file with no dependencies and no build step.

The needle starts by itself: first there is a drawing on the linen, then the wool covers it. Drag, scroll or use the arrow keys to look around; the machine stops to let you look, and quickly finishes whatever you are looking at. **Embroider** sends it back to work.

- **New cloth** starts another chronicle. Any word works as a seed.
- **Next scene** jumps ahead.
- **Music** plays while the needle works.
- **Copy link** copies the address of the place you are looking at: `?seed=1066&x=5000`, plus `&neon=1` for neon thread in 2066.
- **Save PNG** saves the stretch in view, finished, 1800 pixels high.

If the system asks for reduced motion, the cloth is shown already finished and still.

## The chronicle

Each war has two noble houses, with names, lands, coats of arms, castles and beards, and a reason: a cheese, a cow, a goat, a bell, a goose or a snail. The winner of one war is a party in the next.

A war always has a march, a siege, a battle and a rout, seen in turn from far away and from close up. In between, in a different choice and order each time, there may be a fleet on a lake, a camp, a feast, a parley, an avalanche, a moment of peace, hares fighting snails as in the margins of medieval manuscripts, and visits from a dragon, a giant or Death. More rarely it rains fish, a pig is put on trial, or a tower is declared straight.

Between one scene and the next, small things go wrong. A legion asks the way, a thousand years late; a monk corrects the Latin of the caption; a robot cannot tick the box that says it is not a robot. These are dealt from a shuffled deck, different for each seed, so they take a long time to come back. A few run through the whole cloth:

- **Beppus** has one misfortune in every war, in both centuries.
- The cow that was taken up comes back at the end of the same war. She does not say what happened.
- The snail that sets out with a letter in 1066 arrives in 2066.
- Sometimes the machine makes a mistake, says so and goes on.
- Once in a long while a door opens between the two tapestries.

Famous people pass by, each busy with their own story: in 1066 Columbus, Marco Polo, Joan of Arc, Saint Francis, Frederick II with his falcon, Frederick the Great with his potatoes, William Tell, King Arthur, Dante and Leonardo, whatever their dates; in 2066 some androids, droids and motorcyclists you may recognise from the cinema. They are named under the cloth when they are present.

The borders hold animals, hybrids and small jokes. Under the battles they hold the fallen.

## The music

*Ecco la primavera*, a ballata for two voices by Francesco Landini (c. 1325–1397), who was an organist in Florence.

The notes are his. The instruments are made in the browser, with no recordings: a portative organ, a recorder, a fiddle, a shawm, a crumhorn, a lute, drums, and a bell for Death. They change with the scene in view, and so does the tempo: a slow lute in the camp, shawms and drums in the battle, crumhorns for the hares and the snails, and for everything that goes wrong. The tuning is Pythagorean, the one of Landini's time.

The music follows the form of the ballata: refrain, two *piedi*, *volta*, refrain, then a pause before it starts again. The drones, the drums and the choice of instruments are additions. The notes were checked against two modern editions, which differ only in two editorial sharps, in bars 12 and 13; here the first is left out and the second is played.

## How it works

- Every shape is a line in code. Areas are filled with laid-and-couched work, the stitch of the original: parallel woollen threads tied down by a second thread. Outlines are stem stitch, drawn stitch by stitch. The lettering is a stroke alphabet, so it is stitched too.
- The mountains follow the construction of shan-shui-inf: one noisy ridge line, repeated and shrunk towards the foot, then planted with very small trees and houses. Armies seen from far away are a few stitches each.
- Wars are planned one after the other, from the seed, the number of the war and the house that won the previous one, so a seed always gives the same chronicle.
- The cloth is made in pieces, a few milliseconds at a time, and forgotten when it is far away. The drawing and the wool are the same code: the drawing is the outline without the stitches.

The Latin is mock-medieval, in the manner of the captions of the original.

## Credits

- After the Bayeux Tapestry, and the medieval margins that inspired the game Inkulinati.
- The mountains follow the method of [{Shan, Shui}*](https://github.com/LingDong-/shan-shui-inf) by Lingdong Huang. The code here was written from scratch.
- Music by Francesco Landini.
- Idea and direction by Alessandro Devigili, code written with Claude (Anthropic).

## See also

[Neon Shan Shui](https://github.com/AleDevi/neon-shan-shui), an endless generated city made in the same way.

## License

[GNU General Public License v3.0](LICENSE).
