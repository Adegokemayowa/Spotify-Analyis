# Steps Taken

1. Imported the CSV file into Power Query editor

2. Created a date table consisting of 5 columns:
- Date (Primary Key): Showing Distinct dates in the dataset
- DayName: Shows the name of the day on which the track was played
- DOW Number: Showing the day of the week in numerical format ( Monday = 1 and Sunday = 7)
- Weekend_Weekday= Returns weekday if DOW number <= 5 and weekend for 6 & 7 

3. On the Model view page, I created a relationship between the two tables (Spotify History and Date Tables) using the Track Played Date field from the Spotify History table and the Date field from the Date table using a Many-to-one cardinality and a single cross-filter direction.


![data model](https://github.com/Adegokemayowa/Spotify-Analyis/blob/main/Spotify%20Analysis/Data%20Model.png)

4. Created Mesures to aid the visualisation:

```vb
Avg Listening Time = AVERAGE(spotify_history[ms_played])/ 60000
```

```vb
CF Quadrant = 

VAR AvgTime = [Avg Listening Time] <= 'Listening Time (min)'[Listening Time (min) Value]

VAR TrackFreq = [Track Frequency] >= 'Track Frequency (parameter)'[Track Frequency (parameter) Value]

VAR Result = 
    SWITCH(
        TRUE(),
        AvgTime && TrackFreq, 1, --- Low time & High Frequency
        NOT AvgTime && TrackFreq, 2, --- High Time & High Frequency
        NOT AvgTime && NOT TrackFreq, 3, --- High time & Low Frequency 
        AvgTime && NOT TrackFreq, 4 --- Low Time & Low Frequency 
    )
RETURN Result
```
```vb
LatestYearAlbums = 

VAR _LatestYear = MAX('Date Table'[Year])

RETURN 
CALCULATE(DISTINCTCOUNT(spotify_history[album_name]), 'Date Table'[Year] = _LatestYear) 
```
Did the same for Artists and Tracks

```vb
MinMaxAlbums = 

VAR _MaxValue = MAXX(ALLSELECTED('Date Table'[Year]), CALCULATE(DISTINCTCOUNT(spotify_history[album_name])))

VAR _MinValue = MINX(ALLSELECTED('Date Table'[Year]), CALCULATE(DISTINCTCOUNT(spotify_history[album_name])))

VAR _CurrentValue = DISTINCTCOUNT(spotify_history[album_name])

RETURN
    IF(_CurrentValue = _MaxValue || _CurrentValue = _MinValue, _CurrentValue, BLANK())
```
```vb
PY&YoY_KPIAlbums = 

VAR _Latest = [LatestYearAlbums]
VAR _Previous = [PreviousYearAlbums]

VAR _YoY = IF(NOT(ISBLANK(_Previous)), DIVIDE(_Latest - _Previous, _Previous, 0),
                BLANK())

RETURN 
IF(NOT(ISBLANK(_Previous)), 
    "vs PY : " & FORMAT(_Previous, "#,##0") &
    " (" & FORMAT(_YoY, "0.00%") & ")",
    "No Data")
```
Did the same for Artists and Tracks






# Executive Summary
This analysis examines comprehensive Spotify listening data spanning from 2016 to 2024, covering 7,383 albums, 3,835 artists, and 12,724 unique tracks. The data reveals significant patterns in listening behavior, temporal trends, and content preferences that provide valuable insights into music consumption habits.
View the full dashboard [here](https://github.com/Adegokemayowa/Spotify-Analyis/blob/main/Spotify%20Analysis/Spotify%20Analysis%20Dashboard.pdf)
***

# Key Insights
1. Overall Listening Trends and Year-over-Year Performance

Volume Decline Across All Metrics
- Albums: 2,258 in 2024 vs 2,822 in 2023 (-20.19% decline)
- Artists: 1,400 in 2024 vs 1,852 in 2023 (-24.43% decline)
- Tracks: 3,916 in 2024 vs 4,371 in 2023 (-10.42% decline)

This consistent downward trend across all metrics suggests a potential shift in listening patterns, possibly indicating:
- More focused, curated listening (fewer unique items but potentially more replays)
- Lifestyle changes affecting available listening time
- Platform competition or multi-platform usage
- Shift toward other audio content (podcasts, audiobooks)

2. Temporal Listening Patterns

Weekday vs Weekend Distribution
- Weekday listening dominates across all metrics (61-63%)
- Weekend listening accounts for only 37-38%
- This suggests music is integrated into daily routines and work/commute schedules

Hourly Listening Patterns The heatmap reveals distinct behavioral clusters:
- Late Night Peak (11 pm-1 am): Highest activity with 3,800-4,000 tracks
  - Peak at midnight (4,015 tracks)
  - Consistent across all days, suggesting evening/night routine
- Evening Prime Time (5 pm-9 pm): Second major peak (3,500-3,900 tracks)
  - Strongest on weekdays, particularly Wednesday-Friday
  - Likely corresponds to commute and post-work relaxation
- Morning Dip (8 am-12 pm): Lowest activity period (600-1,300 tracks)
  - Minimal listening during typical work hours
  - Suggests the work or school environment may not facilitate music listening
- Afternoon Recovery (1 pm-5 pm): Gradual increase (1,200-3,000 tracks)
  - Building momentum towardthe  evening peak

3. Listening Time Distribution
The scatter plot reveals:
- Most tracks cluster around 2-5 minute listening duration
- Frequency peaks at approximately 80 plays for popular tracks
- Some outliers with longer listening times (up to 20 minutes)
- Distribution suggests a preference for standard-length songs over extended compositions
  
***

# Recommendations
1. Re-engagement Strategies
Address the 2024 Decline
- Investigate causes of the 20-24% year-over-year decrease
- Set listening goals or challenges to increase engagement
- Explore new genres or artists to reinvigorate discovery
- Consider creating themed playlists for different activities
  
Leverage Peak Listening Times
- Create dedicated playlists for late-night hours (11 pm-1 am)
- Develop commute/evening playlists forthe  5-9 pm window
- Maximize engagement during natural high-activity periods
  
2. Content Discovery and Diversification
Genre Exploration
- Current preferences heavily skew toward classic rock and singer-songwriter
- Explore complementary genres: folk, alternative, indie rock
- Use algorithmic recommendations during non-peak hours for discovery
Album vs. Playlist Balance
- Strong album listening (top 5 albums account for significant plays)
- Consider creating more diverse playlists, mixing multiple artists
- Balance deep album dives with cross-artist curation
  
3. Optimize Listening Schedule
Activate Underutilized Time Blocks
- Morning hours (8 am-12 pm) show minimal engagement
- Create focus/productivity playlists for work hours
- Develop morning routine playlists to increase weekday engagement
Weekend Engagement
- Weekend listening is 38% lower than weekdays
- Create weekend-specific content (longer albums, discovery time)
- Use Saturdays/Sundays for exploring new releases
Workday Enhancement
- Wednesday-Friday show strong engagement in evening hours
- Monday-Tuesday could benefit from dedicated content
- Create day-specific playlists to build anticipation
  
4. Platform and Feature Optimization
Shuffle and Skip Behavior
- Data collection indicates tracking of shuffle and skip behavior
- Analyze which contexts benefit from shuffle (discovery, background)
- Identify which content gets skipped to refine playlists
- Create shuffle-optimized playlists for variety
Cross-Platform Consistency
- Data shows multi-platform usage (Android, iOS, Mac, Web, Windows, Cast)
- Ensure seamless experience across devices
- Create platform-specific listening scenarios (mobile for commute, desktop for work)
  
5. Data-Driven Goal Setting
Quarterly Review Metrics
- Track the new artist discovery rate
- Monitor time-of-day distribution shifts
- Measure genre diversity expansion
- Assess engagement trend reversal
  
***

# Conclusion
#### Overall Assessment
This Spotify listening data reveals a highly engaged user with strong musical preferences and established listening patterns. The data spans eight years and demonstrates consistent engagement with music as a daily habit, though recent trends show a concerning decline.
#### Key Takeaways
1. Established Habits with Room for Growth The listener has developed strong temporal patterns (late-night and evening peaks) and clear artist preferences (classic rock, singer-songwriters). However, the 2024 decline signals either external life changes or listening fatigue that requires attention.
2. High Artist Loyalty, Low Discovery The Beatles' dominance (12,897 plays out of total listening) indicates exceptional loyalty but potentially limited exploration. This concentration suggests comfort with familiar content but missed opportunities for musical discovery.
3. Temporal Patterns Reflect Lifestyle The strong weekday preference (61-63%) and specific hourly peaks suggest music is integral to daily routines, particularly evening/night activities. Morning underutilization represents untapped potential.
4. Quality Over Quantity Shift The 2024 decline in unique items played (-10% to -24%) may actually represent a positive shift toward deeper engagement with fewer artists and albums, though this should be monitored to ensure it doesn't indicate disengagement
