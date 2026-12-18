# BAIeaux

A procedurally generated embroidery after the Bayeux Tapestry, in the Alps. Every seed is a different war, about a different futile reason.

![The beginning of the cloth](screenshots/title.jpg)

*HIC MACHINA ACV PINGIT BELLVM QVOD NON FVIT*: here the machine embroiders a war that never happened.

| Over the Alps | The battle | Hares against snails |
|---|---|---|
| ![](screenshots/alps.jpg) | ![](screenshots/battle.jpg) | ![](screenshots/beasts.jpg) |

| The fleet | The dragon | Death | The end |
|---|---|---|---|
| ![](screenshots/fleet.jpg) | ![](screenshots/dragon.jpg) | ![](screenshots/death.jpg) | ![](screenshots/end.jpg) |

## Try it

Download `index.html` and open it. It is one file with no dependencies and no build step.

Drag, scroll or use the arrow keys to unroll the cloth. **Next scene** jumps ahead, **Unroll** scrolls by itself, **New war** draws another one. Type any word as a seed to get its war, or add it to the address: `index.html?seed=1066`. **Save PNG** saves the whole cloth as one picture.

## The story

Each seed chooses two noble houses, with names, lands, coats of arms, castles and beards, and a reason to fight: a cheese, a cow, a goat or a bell. The cloth then tells the war, alternating armies seen from far away with scenes seen from close up:

1. The title, and the hand of the machine. It has six fingers.
2. The army crosses the Alps, then the lord, the bishop and the knights ride past.
3. A fleet on an alpine lake, and a feast where nobody cares about the war (in either order).
4. The siege from afar, then the castle and the reason for the war on top of it.
5. Hares fighting snails, as in the margins of medieval manuscripts.
6. Two armies meet, then the melee.
7. Two of three guests: a dragon, a giant or Death.
8. An avalanche falls on the losers, who flee.
9. The cloth is left unfinished, like the original.

The borders hold animals, hybrids and small jokes. Under the battles they hold the fallen.

## How it works

- Every shape is a line in code. Areas are filled with laid-and-couched work, the stitch of the original: parallel woollen threads tied down by a second thread. Outlines are stem stitch, drawn stitch by stitch. The lettering is a stroke alphabet, so it is stitched too.
- The mountains follow the construction of shan-shui-inf: one noisy ridge line, repeated and shrunk towards the foot, then planted with very small trees and houses. Armies seen from far away are a few stitches each.
- The plan of the whole cloth depends only on the seed. The cloth is embroidered in pieces as you scroll, a few milliseconds at a time.

The Latin is mock-medieval, in the manner of the captions of the original.

## Credits

- After the Bayeux Tapestry, and the medieval margins that inspired the game Inkulinati.
- The mountains follow the method of [{Shan, Shui}*](https://github.com/LingDong-/shan-shui-inf) by Lingdong Huang. The code here was written from scratch.
- Idea and direction by Alessandro Devigili, code written with Claude (Anthropic).

## License

[GNU General Public License v3.0](LICENSE).
