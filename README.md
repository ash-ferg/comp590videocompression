# COMP 590 Video Compression

## Assignment 1 Write-Up

For this assignment, I modified the `assgn1` crate to improve compression while keeping the required rules:

- Encode pixels one at a time.
- Stay fully lossless.
- Use no more than 256 arithmetic coding contexts.

## What I changed

The starter code used one global model for the difference between each pixel and the same pixel in the previous frame.  
My version still uses arithmetic coding, but changes both the prediction and the context modeling.

### 1) Better pixel prediction

Instead of only using the previous frame value, I use a causal median predictor:

`predictor = median(left, up, prior_frame_same_pixel)`

This combines spatial information (`left`, `up`) with temporal information (same location in previous frame).  
Because this predictor is causal, both encoder and decoder can compute it in the same order.

### 2) Residual coding (modulo 256)

I encode:

`residual = current_pixel.wrapping_sub(predictor)`

At decode time:

`reconstructed_pixel = predictor.wrapping_add(residual)`

Using wrapping arithmetic keeps everything in byte range and guarantees exact reconstruction.

### 3) 256 adaptive contexts

I replaced the single model with 256 symbol models (one per context index `0..255`).

The context index is built from two 4-bit pieces:

- High 4 bits: a bucketed version of the prior-frame pixel value.
- Low 4 bits: a bucketed local activity measure from differences among `left`, `up`, and `prior`.

This gives a compact way to separate smooth/detailed regions and dark/bright regions while respecting the 256-context limit.

## Why this should help

If prediction is better, residuals are more concentrated around a few values.  
Arithmetic coding is most efficient when symbol distributions are concentrated, and context splitting makes those distributions sharper than a single global model.

## Reproducibility

Run:

```bash
cargo run -p assgn1 -- -check_decode
```

`-check_decode` verifies losslessness by decoding and comparing every pixel.

## Result on `data/bourne.mp4`

Observed output:

- `10 frames encoded, average size (bits): 2350045, compression ratio: 7.06`

This is a substantial improvement over the baseline output shown in the assignment prompt (~2.50 ratio on the same clip/settings).
