# Spotify Music Analytics Dashboard

A Power BI dashboard exploring what makes music popular and what different genres sound like, using about 114,000 Spotify tracks.


## Demo



https://github.com/user-attachments/assets/afa4334e-17cd-475b-8c5c-92e23c3e94ae



## Pages

### The Big Picture
![Overview](overview.png)

### Behind the Hits
![Artist and track analysis](artist-track.png)

### The Audio DNA
![Audio DNA](audio-dna.png)

### The Sound Universe
A custom animated visual built with Deneb (Vega). Each orbiting dot is a genre. Hover for details and click to explore its audio profile.
![The Sound Universe](sound-universe.png)

## Findings
- Average energy is 0.64, danceability 0.57, valence 0.47 and tempo 122.15 BPM.
- Death-metal has the highest average energy of any genre.
- Classical has the highest average acousticness.

## Tools and techniques
- **Power Query:** split multi-artist tracks into one row per artist, then trimmed and cleaned the names.
- **DAX:** measures for key audio metrics.
- **Deneb (Vega):** custom visual with animation and click interaction, developed with AI assistance.

## Data
Spotify tracks dataset: Source: [Spotify Tracks Dataset by maharshipandya](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset) (listed there under a BSD licence)
