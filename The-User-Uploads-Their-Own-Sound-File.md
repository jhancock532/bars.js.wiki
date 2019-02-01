** 1. Include an input element in your HTML, with type "file". **
```HTML
<label for="audioInput" id="audioInputLabel">Load a sound file from your computer.</label>
<input type="file" id="audioInput"/>
```

** 2. In your JavaScript code, specify the id of the input element. Now define a function for your input elements `onchange` property. This will trigger after the user selects a file, causing the audio to start playing. **
```js
let mV = new MusicVisualiser();

mV.audioPlayer = "soundElement";
mV.audioFileInput = "audioInput";
mV.numberOfBars = 128;

audioInput.onchange = function() { 
  mV.loadAndPlaySoundFile();
};
```

