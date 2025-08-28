# duration-update-youtube-extension
Chrome extension that display the duration and current time of the video considering the current playback rate 

## Just to remember when I get back to this:
- Use this to select the right element:

```javascript 
player = document.querySelector("#movie_player > div.html5-video-container > video")
```

- The `player.currentTime` gets the current time in seconds
- The `player.playbackRate` gets the speed (default = 1)
- The `player.duration` gets the lenght of the video
- To place the element, try to to something similar to the bookmark extension