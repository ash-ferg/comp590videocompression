# COMP 590 Video Compression

## Assignment 1: Context-Adaptive Residual Coding

This implementation modifies `assgn1` with a stronger lossless model while keeping the assignment constraints:

- Pixels are encoded one at a time.
- Coding is lossless.
- Exactly 256 arithmetic coding contexts are used.

### Strategy implemented

For each pixel, a causal predictor is computed as:

- `predictor = median(left, up, prior_frame_same_pixel)`

Then a modulo-256 residual is encoded:

- `residual = current_pixel.wrapping_sub(predictor)`

The arithmetic coding context index is in `[0, 255]` and is built from:

- High 4 bits: bucketed prior-frame pixel value.
- Low 4 bits: bucketed local spatial activity from `left`, `up`, and `prior` differences.

Encoder and decoder use the same predictor/context logic, so reconstruction is exact.

### Result on `data/bourne.mp4`

Measured using:

```bash
cargo run -p assgn1 -- -check_decode
```

Output summary:

- `10 frames encoded, average size (bits): 2350045, compression ratio: 7.06`

