## Summary

```
GUI Range

GUI Range


                ⟶  GUI sink                                                
Osmocom Source  ⟶  Band Pass Filter  ⟶  WBFM Receive  ⟶  Rational Resampler  ⟶  Audio Sink                          

```

- Have a (working) slider to pick the frequency that you're tuning in to. Working means your physical SDR changes frequency when the slider changes
- Demodulate the sound and play it (i.e., demodulate the center of the spectrum that you're viewing, just like in the FM Radio)
- Set `samp_rate` to 10000000 (10 Million)
- Have the following sinks connected from the osmocom source:
  - Frequency
  - Waterfall
  - Time
  - Constellation
- Have the centers of the Freq and Waterfall sinks set correctly (OR SET TO ZERO)
- Have the bandwidths of the Freq and Waterfall sinks set correctly
- For the center frequency slider, set the "Stop" to 500 Million, and "Step" to 10000 


## How to set the Parameters

All parameters are the same as the [FM Receiver](https://github.com/python-can-define-radio/sdr-course/wiki/110-GNU-Radio-FM-Receiver), with the following modifications:


### For the GUI Chooser:

- This block exists in the FM Receiver, but not in the Spectrum Analyzer. So, delete it if you haven't already.

### For BOTH Waterfall sinks:

- Delete these too.

### For the `center_freq_slider` GUI Range:

- Id: `center_freq_slider`
- Default Value: `107.9e6`
- Start: `89e6`
- Stop: `500e6`
- Step: `10e3`

### For the `samp_rate` variable (Not pictured above):

- Value: `10e6`

### For the GUI sink:

- Leave all as defaults.


## Discussion

The sample rate here is slightly higher than the FM Receiver, so it shows a slightly larger slice of the spectrum.