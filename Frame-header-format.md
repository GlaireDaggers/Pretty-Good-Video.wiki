```
// little endian

struct PGV_FrameGroup {
	u32 len;			// number of frames in group. first frame is i-frame, remaining frames are p-frames
	u8 huffman_table[256];		// probability table for each 8-bit symbol
	PGV_Frame frames[len];
}

struct PGV_Frame {
	union {
		PGV_IFrame i;
		PGV_PFrame p;
	}
}

struct PGV_IFrame {
	u32 encoded_len;		// size of huffman compressed data blob
	u32 decoded_len;		// size of data blob after huffman decoding
	u8 data[encoded_len];		// encoded data blob (after decompression & runlength decoding, contains data for Y, U, and V planes)
}

struct PGV_MotionVector {
	i8 x;
	i8 y;
}

struct PGV_PFrame {
	PGV_MotionVector delta_y[];	// one vector per block in Y plane
	PGV_MotionVector delta_u[];	// one vector per block in U plane
	PGV_MotionVector delta_v[];	// one vector per block in V plane
	
	u32 encoded_len;		// size of huffman compressed data blob
	u32 decoded_len;		// size of data blob after huffman decoding
	u8 data[encoded_len];		// encoded data blob (after decompression & runlength decoding, contains data for Y, U, and V planes)
}
```