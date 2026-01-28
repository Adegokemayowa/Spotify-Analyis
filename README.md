# Spotify-Analyis

## Introduction: 
In today’s digital music era, understanding listening patterns is crucial for both users and streaming platforms. This analysis focuses on Spotify Albums Data, providing insights into user engagement with albums over time. The dataset contains data from 2015 to 2024, consisting of 149,860 rows and 11 columns(fields). The dataset was previously cleaned before download.

The dataset was gotten from [here](https://drive.google.com/drive/folders/1Z0US79GzY3gNg0fxySFVYOARQVRpY-j7)



# Field Descriptions:

#### Spotify_track_uri (PRIMARY KEY):
  A unique identifier assigned to each track in Spotify’s database. (e.g., spotify:track:3n3Ppam7vgaVa1iaRUc9Lp). Helps link tracks to their metadata and allows for cross-    referencing with Spotify’s catalog.
  
  
#### ts (Timestamp):
The exact time (in UTC) when the track stopped playing. (e.g., 2024-02-07T14:30:45Z). Used for analyzing listening patterns, session durations, and track end times.


#### Platform: 
The device or platform used to stream the track. Helps understand where users are consuming music.
Possible Values:
- "desktop" (Windows/Mac app)
- "mobile" (iOS/Android app)
- "web" (Spotify Web Player)
- "smart_speaker" (Amazon Echo, Google Home, etc.)


#### ms_played:
The total number of milliseconds the track was played before stopping or skipping. (e.g., 215000 for 3 minutes 35 seconds). Useful for engagement analysis, identifying completed plays, and calculating revenue (as Spotify pays artists based on streaming duration).

#### track_name: 
The title of the song being played. Helps in analyzing the most played tracks.

#### artist_name: 
The name of the artist performing the song. Useful for ranking popular artists and identifying user preferences.

#### album_name: 
The name of the album the track belongs to. Helps analyze album popularity and user listening trends.

#### reason_start: 
The reason why the track started playing. Helps understand user behavior and track engagement patterns.
Possible Values:
- "trackdone" (Previous track ended)
- "clickrow" (User manually selected the song)
- "backbtn" (User pressed back)
- "fwdbtn" (User pressed next)
- "playbtn" (User pressed play)
- "autoplay" (Spotify automatically selected the next track)

#### reason_end:
The reason why the track stopped playing. Helps identify why users stop listening to tracks, which is crucial for retention analysis.
Possible Values:
- "trackdone" (Track finished playing)
- "endplay" (User paused or stopped playback)
- "fwdbtn" (User skipped to the next track)
- "backbtn" (User went back to the previous track)
- "logout" (User logged out or session ended)

#### shuffle: 
Boolean field that indicates whether shuffle mode was enabled during playback. Helps analyze how often users use shuffle mode in their listening sessions.

#### skipped: 
Boolean field that indicates whether the user skipped the song before it finished. Important for understanding user engagement, drop-off rates, and song popularity.


# Business Requirements:

## For Albums:

Total Albums Played Over Time – Track how album listening trends change over months and years.
Number of Albums Listened by Year – Identify annual listening habits and volume (Find the Min and Max Albums in the view).
Albums Played on Weekday & Weekend – Identify the Pattern of music listening on weekdays and weekends.
Top 5 Albums – Identify the most played albums based on listening frequency.
Latest Year vs Previous Year Analysis – Compare album consumption between the latest and previous years to see if users are returning to use the platform, and or if more users are using the platform, including:
LY (Latest Year) vs PY (Previous Year) Trends
YoY (Year-over-Year) Growth Analysis

## For Tracks:

Total Tracks Played Over Time – Monitor how track listening trends change across months and years
Number of Tracks Listened by Year – Identify annual listening habits and track diversity. (Find the Min and Max Tracks in the view).
Tracks Played on Weekday & Weekend – Identify the Pattern of music listening on weekdays and weekends.
Top 5 Tracks – Identify the most played tracks based on listening frequency.
Latest Year vs Previous Year Analysis – Compare track engagement between the latest and previous years, including:
LY (Latest Year) vs PY (Previous Year) Trends
YoY (Year-over-Year) Growth Analysis

## For Artists:

Total Artists Played Over Time – Track how artist listening trends evolve across months and years.
Number of Artists Listened by Year – Identify annual listening habits and artist diversity. (Find the Min and Max Artists in the view).
Artists Played on Weekday & Weekend – Identify the Pattern of music listening on weekdays and weekends.
Top 5 Artists – Identify the most played artists based on listening frequency.
Latest Year vs Previous Year Analysis – Compare artist engagement between the latest and previous years, including:
LY (Latest Year) vs PY (Previous Year) Trends
YoY (Year-over-Year) Growth Analysis


## Listening Patterns:

Listening Hours Analysis – Identify peak listening times using a Heat Map that visualizes patterns across hours and days, with color intensity indicating intensity.
Average Listening Time (min) vs Track Frequency – Quadrant Analysis to categorize tracks based on:
High Frequency & High Listening Time – Most engaging tracks 
Low Frequency & High Listening Time – Niche but impactful tracks
High Frequency & Low Listening Time – Short & frequently played tracks
Low Frequency & Low Listening Time – Less popular tracks







