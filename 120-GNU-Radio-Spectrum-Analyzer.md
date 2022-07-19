## Summary

- _(Note: the ~~ means it's the same as FM Radio.)_
- ~~ Have a (working) slider to pick the frequency that you're tuning in to. Working means your physical SDR changes frequency when the slider changes
- ~~ Demodulate the sound and play it (i.e., demodulate the center of the spectrum that you're viewing, just like in the FM Radio)
- Set `samp_rate` to 10000000 (10 Million)
- Have the following sinks connected from the osmocom source:
  - Frequency
  - Waterfall
  - Time
  - Constellation
- Have the centers of the Freq and Waterfall sinks set correctly (OR SET TO ZERO)
- Have the bandwidths of the Freq and Waterfall sinks set correctly
- For the center frequency slider, set the "Stop" to 500 Million, and "Step" to 10000 