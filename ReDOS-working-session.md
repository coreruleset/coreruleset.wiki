## Intro

With new tooling shining a light into the different regexes, there are some that will need attention as they seem to be leading to exponential times, hence potentially being vulnerable to ReDOS (there are some we will take a look).

### Tooling

We used tools to find out which ones might be prone to have exponential times. One tool we use for such purposes is [redos checker](https://devina.io/redos-checker).

For each regex that is tagged as exponential then:
- use crs-toolchain to generate each regex, e.g.: `crs-toolchain regex generate 9XXXXX` (change 9XXXXX).
- paste the text into the tool above, and take a look at the _hotspots_.
- try to break the hotspot by removing the backtrackings or repeated patterns.
- document the findings

## Future

- add a github action that warns/breaks when we are changing a regex and introducing dangerous constructs
- add text to the CONTRIBUTING file with more tips about how to generate less "dangerous" regexes