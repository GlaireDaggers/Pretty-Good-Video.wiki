```
// little endian

struct PGV_PlaneData {
	PGV_Block blocks[];	// scan-order array of 16x16 blocks in plane
}

struct PGV_Block {
	PGV_Subblock[4];	// scan-order array of 8x8 subblocks
}

struct PGV_Subblock {
	u8 dct[64];		// zigzag-order array of quantized DCT coefficients
}
```