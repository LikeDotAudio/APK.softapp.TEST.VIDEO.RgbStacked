# Development ideas: TEST.VIDEO.RgbStacked

Ideas that are visible in the code and its comments. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is split out of the SPOG test bench (`meter-input`). The idea: one instrument, one repository, one tile, usable inside SPOG or alone.

## The working reference

`drawRGBStacked` in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/scopes-video.ts` gives each channel its own full-width lane (red top, green middle, blue bottom) with lines at 0, 50 and 100.

The difference from a parade is the timebase: stacked lanes keep the full width for each channel, so one picture column has the same x position in all three.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository.

## Ideas the earlier pages stated

The first roadmap index named WebGPU acceleration and hardware probe integration. No code for either exists here.

## A declared topic

`display.json` reserves `APK.audio/Test/RgbStacked`. It points to a bus output that the code does not have yet.
