## Produce custom train for exclusive channel
* output: HIPO format with all banks per event but only events with two pions are saved
* x6 factor data reduction compared to nSidis
  * fall 2018 inbending: custom train (215 Gb) vs nSidis (1.2 Tb)
* frequency: once or twice
* production: 1 day maybe few, depending on farm
  * 02/04/2022 run: 6 mins
* groovy script for (e,pi<sup>+</sup>,pi<sup>-</sup>,X) events: [gist](https://gist.github.com/drewkenjo/33b535e7750554bac284391c1537bb6e)

## Produce ROOT files from custom train
* output: ROOT files with only relevant information
* data reduction:
  * fall 2018 inbending: ROOT files (Gb) vs custom train (215 Gb) vs nSidis (1.2 Tb)
* frequency: occasionally at the beginning of the analysis, infrequently at the end
* production: 1 day maybe less
* example of groovy script:

## Analysis of ROOT files:
* Jupyter@jlab, laptop, desktop, ifarm
* time to process: minutes/hours

