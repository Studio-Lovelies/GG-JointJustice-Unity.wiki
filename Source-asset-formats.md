# Overview
Various departments work with various file types and tools. This page offers guidelines on how to provide assets to the programmers for integration into Unity.

- Save your **original data** in a format that is lossless and easy to work with **for you and your department**
- In addition to your original data, offer a **separate export** to **the programming team** in the following formats, to enable easy integration of your assets into Unity

# Audio
This applies to both sound effects and music.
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
![image](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/3fd822a6-91d6-4c0d-b3d2-d4254ee00f40)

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
![animated](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/2c8becd4-807f-4f2d-bdbf-04f3ea5c95d6)  
To change timings, either change the timings in the Unity editor or repeat the frames inside the source .png file:  
![image](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/141e5155-3bd7-4358-ae1e-621dede5d60c)  
![animated delayed](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/assets/1689033/b9ac9b4c-7c35-4b4c-928b-db210eeb2142)
