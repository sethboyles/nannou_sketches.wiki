Crate here: https://docs.rs/noise

## creating noise
```
use nannou::noise::{NoiseFn, Perlin};



let noise = Perlin::new();

let this_noise = noise.get([x as f64, y as f64]);
```

Note: the noise `get` methods require the passed in parameters to be f64.
Passing in integers for all coordinates will always return zero, add a decimal amount
