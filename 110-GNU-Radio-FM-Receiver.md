## Summary

```
GUI Range

GUI Range


                ⟶  Waterfall sink                                            ⟶  Waterfall sink
Osmocom Source  ⟶  Band Pass Filter  ⟶  WBFM Receive  ⟶  Rational Resampler  ⟶  Audio Sink                          

```

- Have a (working) slider to pick the frequency that you're tuning in to. Working means the HackRF changes frequency when the slider changes
- Demodulate the sound and play it
- Have two (2) waterfall sinks: one before demod, and one after demod
- Have the centers of the waterfall sinks set correctly (OR SET TO ZERO)
- Have the bandwidths of the waterfall sinks set correctly
- Working IF Gain slider (moving the slider changes the IF Gain)
- Working GUI Chooser to pick a station from a list


## How to set the Parameters

### For the First GUI Range:

- Id: `if_gain_slider`
- Default Value: `24`
- Start: `0`
- Stop: `40`
- Step: `8`

### For the Second GUI Range:

- Id: `center_freq_slider`
- Default Value: `98.5e6`
- Start: `89e6`
- Stop: `108e6`
- Step: `1e3`

### For the Band Pass Filter:

- FIR Type: `Complex -> Complex (Complex Taps) (Decim)`
- Low Cutoff Freq: `-100e3` (notice the negative)
- High Cutoff Freq: `100e3`
- Transition Width: `100e3`

### For the `samp_rate` variable (Not pictured above):

- Value: `8e6`

### For the Osmocom Source:

- Ch0: Frequency (Hz): `center_freq_slider`
- Ch0: Frequency Correction (ppm): `0`
- Ch0: RF Gain (dB): `0`
- Ch0: IF Gain (dB): `if_gain_slider`
- Ch0: BF Gain (dB): `32`

### For the WBFM Receive:

- Quadrature Rate: `samp_rate`
- Audio Decimation: `1`

### For the Rational Resampler:

- Type: `Float -> Float (Real Taps)`
- Interpolation: `int(48e3)`
- Decimation: `int(samp_rate)`

### For the Audio Sink:

- Sample Rate: `48 kHz` (Pick from drop-down menu)

### For the LEFTMOST Waterfall Sink (connected from the Osmocom Source):

- Leave all as defaults.

### For the RIGHTMOST Waterfall Sink (connected from the Rational Resampler):

- Bandwidth (Hz): `48e3`

## Discussion


