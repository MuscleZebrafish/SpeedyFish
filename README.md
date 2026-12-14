# SpeedyFish ReadMe

[![](https://github.com/MuscleZebrafish/SpeedyFish/blob/main/Banner.jpg?raw=true)](https://github.com/MuscleZebrafish/SpeedyFish)An R ShinyLive WebApp to analyze & graph zebrafish larval freeswimming behaviors. [Quicklink](https://musclezebrafish.github.io/SpeedyFish/) for ease of access!

Currently, this WebApp only works in Firefox, though Chromium browser support is in the works!

## Data preparation:

Files should be raw exports from EthoVision, with one exception. Check cell B4 ("Trial Name") on the first tab of each sheet you upload to make sure that it's unique and you know how it maps to your experiment, as this is used to create the identifier for your Experimental Group key.

Ensure that all groups have at least 1 track in them, or in Tab 2 exclude any groups with only 1 track, in order for proper calculation of confidence intervals.

## References:

This is a web app to automate a process demonstrated in Adekeye et al 2026, which we describe in a TechnoFish paper (in prep), both by the [Talbot Lab](https://www.talbotlab.org/). Corresponding author/contact for both papers is [Dr. Jared Talbot](mailto:jared.talbot@maine.edu).

## Code References

We used R v. 4.6.1 (R Core Team 2026) and the following R packages: bsicons v. 0.1.2 (Sievert 2023), bslib v. 0.12.0 (Sievert et al. 2026), DT v. 0.34.0 (Xie et al. 2025), pacman v. 0.5.1 (Rinker and Kurkiewicz 2018), resample v. 0.6 (Hesterberg 2022), shiny v. 1.16.0 (Chang et al. 2026), shinyFeedback v. 0.4.0 (Merlino and Howard 2021), tidyverse v. 2.0.0 (Wickham et al. 2019), viridisLite v. 0.4.3 (Garnier et al. 2026), running in RStudio v. 2026.11.0.203 (Posit team 2026).
