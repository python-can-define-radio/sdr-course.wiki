## Disclaimer

Intentionally disrupting someone's wireless connection (i.e., using a jammer) is illegal in most countries. This should only be used for research purposes in an environment that is sufficiently radio-shielded from other electronics.

## Summary

```
GUI Range        GUI Range        GUI Range

Noise Source  ⟶  Low Pass Filter  ⟶  Osmocom sink
                                  ⟶  Waterfall sink
```

- In the Low Pass Filter, the **cutoff** and **transition width** should be sliders.
- Know how to change Noise Type in Noise Source.
- Know how to pick the frequency on which you are jamming.
- Strongly Recommended: Have a slidable frequency to control where you are jamming.

## How to set the Parameters

### For the `samp_rate` variable:

- Value: `2e6`

### For the Low Pass Filter:

- Cutoff Freq: `cut_freq_slider`
- Transition Width: `tr_width_slider`

### For the First GUI Range (Not pictured above)

- Id: `cut_freq_slider`
- Default Value: `200e3`
- Start: `100e3`
- Stop: `1e6`
- Step: `50e3`

### For the Second GUI Range (Not pictured above)

- Id: `tr_width_slider`
- Default Value: `200e3`
- Start: `100e3`
- Stop: `1e6`
- Step: `50e3`

### For the Noise Source:

- Leave all as defaults.

### For the Osmocom Sink

- Ch0: Frequency (Hz): `freq_slider`
- Ch0: Frequency Correction (ppm): `0`
- Ch0: RF Gain (dB): 0
- Ch0: IF Gain (dB): 32
- Ch0: BF Gain (dB): 32

### For the Third GUI Range (Not pictured above)

- Id: `freq_slider`
- Default Value: `98.5e3`
- Start: `89e3`
- Stop: `108e3`
- Step: `1e3`

### For the Waterfall Sink:

- Leave all as defaults.

## Discussion

### Noise Types

- Notice that the Noise Source has multiple Noise Types. As per the [documentation](https://wiki.gnuradio.org/index.php/Noise_Source), only Uniform and Gaussian are supported. As a result, the other two Noise Types will produce nothing, and the Waterfall will, as a result, be empty.
- What's the difference between Uniform and Gaussian? Try it yourself!  
  Here's the easiest way to see the difference: `Noise Source ⟶ Time Sink`  
  (I am not an expert on the practical implications of this difference, but I believe that Gaussian is more similar to  "naturally occurring" noise.)

### Filter parameters

_Info coming soon_



