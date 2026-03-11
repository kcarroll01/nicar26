# nicar26-flightmap
file.path(R.home("bin"), "Rscript.exe")
q()
library(leaflet)
install.packages("leaflet")
library(leaflet)
library(geosphere)
library(tibble)
locs <- tibble(
label = c("ATL", "IND"),
lat = c(33.6324, 39.7223),
lon = c(-84.4333, -86.3020)
)
# Calculate great circle path
inter <- gcIntermediate(
c(locs$lon[1], locs$lat[1]),
c(locs$lon[2], locs$lat[2]),
n=50, addStartEnd=TRUE
)
# Plot
leaflet() %>%
addTiles() %>%
addPolylines(data=inter, color="red") %>%
addCircleMarkers(data=locs, ~lon, ~lat, popup=~label)
install.packages("htmlwidgets")
NICAR_route_map <- leaflet() %>%
addTiles() %>%
addPolylines(data=inter, color="red") %>%
addCircleMarkers(data=locs, ~lon, ~lat, popup=~label)
library(leaflet)
library(geosphere)
library(tibble)
library(tidyverse)
locs <- tibble(
label = c("ATL", "IND"),
lat = c(33.6324, 39.7223),
lon = c(-84.4333, -86.3020)
)
# Calculate great circle path
inter <- gcIntermediate(
c(locs$lon[1], locs$lat[1]),
c(locs$lon[2], locs$lat[2]),
n=50, addStartEnd=TRUE
)
# Plot
NICAR_route_map <- leaflet() %>%
addTiles() %>%
addPolylines(data=inter, color="red") %>%
addCircleMarkers(data=locs, ~lon, ~lat, popup=~label)
install.packages("htmlwidgets")
library(htmlwidgets)
View(NICAR_route_map)
View(NICAR_route_map)
saveWidget(NICAR_route_map, file = "NICAR_route_map.html", selfcontained = TRUE)
saveWidget(NICAR_route_map, file = "NICAR_route_map.html", selfcontained = TRUE)
saveWidget(NICAR_route_map, file = "NICAR_route_map.html", selfcontained = TRUE)

