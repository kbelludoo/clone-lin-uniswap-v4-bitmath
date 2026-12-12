# clone-lin-uniswap-v4-bitmath

Experimental LIN clone of Uniswap v4 `BitMath.mostSignificantBit` / `leastSignificantBit` (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_bitmath/`, `make uniswap-v4-bitmath-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_bitmath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Word `x` is a function argument.

## What this is not

- Not mainnet uint256 / uint8 / Uniswap v4 TickBitmap parity
- Yul assembly, De Bruijn tables, `byte()` lookup and host uint256 are **not executed**
- LPFeeLibrary, ProtocolFeeLibrary, ParseBytes/BeforeSwapDelta, SwapMath and LiquidityMath are cloned separately
- Zero and negative words fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/BitMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `6c20495bbfd7b98c0c44fe6dbaa1029906794e1c` SHA-256 `e8a45eb3d57f9427fc47bbb2543c1a6a5f394113b378123ac7ca9f113a7502b4`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
