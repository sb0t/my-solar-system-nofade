# My Solar System (no-fade trails)

A modified build of PhET's [My Solar System](https://phet.colorado.edu/en/simulation/my-solar-system) where the orbit paths never fade out.

🔗 Live demo: <https://sb0t.github.io/my-solar-system-nofade/>

## Tweaks
| Repo                  | Links                                                                                                         | Change                                                                               |
|-----------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `my-solar-system`     | [OLD](https://github.com/phetsims/my-solar-system) \| [FORK](https://github.com/sb0t/my-solar-system)         | `PathsCanvasNode.ts` draws the path as a solid line (no fade, no cutoff)             |
| `solar-system-common` | [OLD](https://github.com/phetsims/solar-system-common) \| [FORK](https://github.com/sb0t/solar-system-common) | `MAX_PATH_DISTANCE` is now unlimited, and `MAX_PATH_POINTS` goes from 5800 to 100000 |
| `joist`               | [OLD](https://github.com/phetsims/joist) \| [FORK](https://github.com/sb0t/joist)                             | Added navbar credit and dedication lines next to the PhET logo                       |

## Known Limits

- Paths are capped at 100,000 points to limit memory use. Very long runs may slow down.
- This is built from PhET's last public commits (e.g. `my-solar-system` at `4483528`, 4 June 2026). It may differ from the current official version.

## Credits

"My Solar System" is an educational simulation by <a href="https://phet.colorado.edu/" target="_blank">PhET
Interactive Simulations</a>
at the University of Colorado Boulder. This is an unofficial adaptation, not a PhET release. The original simulation (with fading paths) is at: https://phet.colorado.edu/en/simulation/my-solar-system

This project is licensed under GPL-3.0, see [LICENSE](LICENSE). Some dependencies use other licenses (see upstream repos).

Custom-made for my former physics teacher, Mr. Chris Strahler.