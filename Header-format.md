```
// little-endian

struct PGV_Header {
	u8 magic[8];			// PGVIDEO\0
	u32 version;			// 100
	u32 video_frames;		// number of frames in video chunk
	u32 video_width;		// width of each video frame
	u32 video_height;		// height of each video frame
	u32 video_framerate;		// framerate of video
	u32 audio_samples;		// number of samples per channel in audio chunk
	u32 audio_samplerate;		// samplerate of audio data
	u32 audio_channels;		// number of channels in audio chunk
	u32 audio_sync;			// sync hint - if >0, number of exact audio samples per video frame
	u32 video_offset;		// offset from start of file to video chunk
	u32 audio_offset;		// offset from start of file to audio chunk
}
```