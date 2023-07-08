# Audio
| Property | Value |
| --- | --- |
| File container | `.wav` / lossless `.ogg` |
| Channels | 2 (Stereo) |
| Bits per sample | 24 |
| Sample rate | 44100 |

Generally, avoid lossy containers (`.mp3`) and codecs (`Theora`).

# Sprites
## Bachgrounds
| Property | Value |
| --- | --- |
| File ending | `.png` |
| Width | 320px |
| Height | 180px |

Sprites should always be 320x180, even if the actual object is smaller.   
| Full image (320x180) | Partial image (still 320x180) |
| -- | -- |
| ![CourtDefense1](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/69b232e5-b29d-41ad-b926-81e306af5e55) | ![CourtDefense2](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/b2af619d-8168-4037-a7e8-4afd591f51ca) |

This allows easy layering:  
![image](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/80f63a7d-fb22-40b3-a4c2-937bf5d11d32)

## Animated Sprites

| Property | Value |
| --- | --- |
| Width | 320px x _Frame Count_ |
| Height | 180px |
| File ending | `.png` |
| Interlacing | Non-interlaced |
| Color space | RGB with Alpha |

Animated sprites should be 180px in height and 320px in width **per frame**.  
**Example:** If you need 5 frames, 320px x 5 frames = 1600px.

![Nodding_ani](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/bcc550a5-8f63-4a39-b713-820e0db68247)
