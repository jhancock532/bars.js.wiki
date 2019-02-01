**0. Use the `numberOfBars` property.**
```js
let mV = new MusicVisualiser();
mV.numberOfBars = 123;
```
***
**Warning! `numberOfBars` cannot be increased larger than `fftSize/4`**
***
The `numberOfBars` can be at most `fftSize/4`, so it will be automatically reduced to this value if you try and increase it beyond that value. A warning will be logged to the console.

**1. Use the `fftSize` property.**
This loosely defines how many samples we take from the frequency spectrum. As the underlying code uses a Fast Fourier Transform, the value you set the `fftSize` property must be 128, 256, 512, 1024 or 2048.
```js
let mV = new MusicVisualiser();
mV.fftSize = 1024;
```
***
**Warning! Updating `fftSize` may change the size of the `bars` array.**
***
The number of bars (the length of the `bars` array) can be at most `fftSize/4`, so it will be automatically reduced to this value if you reduce the `fftSize` to a value small enough. A warning will be logged to the console.

**2. Use the `smoothingConstant` property.**
This controls how much smoothing is applied to the frequency spectrum over time. Accepts a value between 0 and 1. The lower the value, the less smoothing is applied - the default is 0.8.
```js
let mV = new MusicVisualiser();
mV.smoothingConstant = 0.3;
```
