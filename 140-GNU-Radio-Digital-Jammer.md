## Disclaimer

Intentionally disrupting someone's wireless connection (i.e., using a jammer) is illegal in most countries. This should only be used for research purposes in an environment that is sufficiently radio-shielded from other electronics.

## Summary

```
Random source  ⟶  Constellation modulator  ⟶  Osmocom sink
                                           ⟶  Waterfall sink
```

- Also have a Constellation Object, set to BPSK
- The constellation modulator must have a correctly set constellation attribute.
- Know how to pick the frequency on which you are jamming.
- Strongly Recommended: Have a slidable frequency to control where you are jamming.
