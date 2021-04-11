|<sub>properties</sub>|<sub>action</sub>|
| :-: | :- |
|<sub>preload</sub>|<sub>tells the browser what to do when the page loads<br/>- **none**: browser shouldn’t load the video until the user presses play<br/>- **auto**: browser should download the video when the page loads<br/>- **metadata**: browser should just collect information (_**EX: size, 1st frame, track list, duration**_)</sub>|
|<sub>poster</sub>|<sub>specify an image to show while the video is downloading or until the user plays the video</sub>|
|<sub>width</sub>|<sub>specifies the width of the frame</sub>|
|<sub>height</sub>|<sub>specifies the height of the frame</sub>|
|<sub>controls</sub>|<sub>indicates that the browser should supply its own controls for playback</sub>|
|<sub>autoplay</sub>|<sub>indicates that the video should start playing automatically</sub>|
|<sub>loop</sub>|<sub>indicates that the video should start playing again once it has ended<br/>browser should supply its own controls for playback<br/>date must be specified</sub>|
```html
<video width="400" controls>
  <source src="mov_bbb.mp4" type="video/mp4">
  <source src="mov_bbb.ogg" type="video/ogg">
  <p>Your browser does not support the audio element.</p>
</video>  
```