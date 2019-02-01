**Use the `paused` property.**
```js
let mV = new MusicVisualiser();

mV.paused = true; //Pauses the music.
mV.paused = false; //Plays the music from where it was paused.
```

This property accepts any truthy value. It is defined in `bars.js` with the following:

```js
  set paused(pauseMusicVisualisation){
    if (pauseMusicVisualisation) {
      this._audioPlayerElement.pause();
      this._paused = true;
    } else {
      this._audioPlayerElement.play();
      this._paused = false;
    }
  }
  
  get paused(){
    return this._paused;
  }
```