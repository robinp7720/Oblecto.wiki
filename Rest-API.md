## /shows/
### /shows/list/:sorting/:order

## /series/
### /series/:id/info
### /series/:id/index
### /series/:id/episodes
### /series/:id/poster

## /movies/
### /movies/list/:sorting/:order

## /movie/
### /movie/:id/poster
### /movie/:id/fanart
### /movie/:id/info
### /movie/:id/play

## /episodes/
### /episodes/list/:sorting/:order

## /episode/
### /episode/:id/image.png
### /episode/:id/play
### /episode/:id/next
Returns an episode object of the next episode from the episode with id \:id

## /watching
Returns a list of episode objects which have a progress of less then 90% but have been actively tracked before.