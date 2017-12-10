By using Spotify's API and the R package Spotifyr, I can pull information from artists, playlists, and most parts of Spotify. 

To start I analyzed the data on some albums and songs for one of my favorite artists, Iggy Pop. 

```
ggplot(iggypop, aes(x = loudness, y = album_name)) + 
  geom_density_ridges() + 
  labs(x = "Loudness",y = "Album Name")
ggtitle("Ridgeplot of Iggy Pop Loudness", subtitle = paste0("Based on loudness pulled from Spotify's Web API with spotifyr"))
```
![](https://i.imgur.com/zebJ1Va.png)

The R code above creates a a ridgeline graph with the ggplot2 and ggridge packages in R. In this case the ridgeline is a measure of Loudness for each of Iggy Pop's Albums. 

```
iggypop_data <- data.frame(iggypop$speechiness, iggypop$acousticness, iggypop$instrumentalness, iggypop$liveness, iggypop$valence, iggypop$tempo, iggypop$duration_ms, iggypop$danceability)
round(cor(iggypop_data),2)
View(round(cor(iggypop_data),2))

corrplot(igcor, method = "circle")
```
![](https://i.imgur.com/h5IooHb.png)

Useing the corrplot package and creating a smaller dataframe I ran a correlation test and created a correlation plot for all of Iggy Pop's songs. The strongest correlation in this case was between danceability and valance, which makes sense, as valance is Spotify's variable that roughly corresponded with "happiness" it tends to be easier to dance to happy songs.

```
my_track_features <- get_user_audio_features('schonanl')

not_mine <- c("Your Top Songs 2016", "Vietnam War Era Music", "The Young Pope: Official Playlist", "Spotify.Me", "SLEEP B", "SLEEP A", "Metal Gear Solid V - The Phantom Pain", "Hotline Miami OST", "Fallout: New Vegas", "Danger Mouse Jukebox", "<U+2116> 7", "Spoken Word", "Comrade Schonander's Party Playlist")
my_track_features <- filter(my_track_features, !playlist_name %in% not_mine)

ggplot(my_track_features, aes(x = danceability, y = playlist_name)) + 
  geom_density_ridges() + 
  labs(x = "Danceability",y = "Playlist Name") +
  theme_economist()
ggtitle("Ridgeplot of danceability for my playlists", subtitle = paste0("Based on loudness pulled from Spotify's Web API with spotifyr"))
```
![](https://i.imgur.com/2qlWqs9.png)

A ridgeplot like earlier, except it measures the danceability of my playlists. Firstly using spotifyr I called my own audio features. Secondly I cleaned out all the playlists from the data set that were not my own. Thirdly, I then like in the earlier ridge plot used ggplot2 and ggridge to create a ridgeplot. Finally just for fun using ggtheme I made the theme like the theme of The Economist graphs to make it look nicer. 

