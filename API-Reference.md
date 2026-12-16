# API Reference

## Core Logic (`lib/npm-package/index.js`)

### generatePairs()
Returns the 12 complementary pairs summing to 33:
```json
[{"a":5,"b":28},{"a":6,"b":27},...,{"a":16,"b":17}] ### triadBond(a, b)
Computes the triad carry from a complementary pair.
- Input: `a`, `b` where `a + b = 33`
- Output: `34` (33 + 1-up carry)

### rodenResonance()
Computes the 3·6·9 resonance.
- Output: `{ product: 162, carry: 32 }`

### version()
Returns `"1.0.0"`.