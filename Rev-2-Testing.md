# Testing 
## Bandpass Filter 
![Bandpass Filter Build](https://github.com/KonradMcClure/SDR_Receiver/blob/master/images/Prototypes/Proto_Rev2_BandpassFilterSmall.jpg)
![Bandpass Filter Test](https://github.com/KonradMcClure/SDR_Receiver/blob/master/images/Testing/BandpassFilterTest.png)

Given the bandpass filter is on one edge of the board, it seemed like an ideal place to start for assembly and testing. Using the [Digilent Analog Discovery 2](https://store.digilentinc.com/analog-discovery-2-100msps-usb-oscilloscope-logic-analyzer-and-variable-power-supply/) (DAD2) Network window, I was able to create a bode plot of the output as the DAD2 swept from 10kHz to 10MHz. Our band that we are aiming for is 5-10MHz, and while initially it looks as if the results are not as intended, peaking around 3MHz, it appears to start to curve back up, which is not terribly surprising, as many of the bandpass filters we tested with in LTspice had a concave top, with the edges slightly higher than the center. While we don’t have a good way of testing higher frequencies, we are at least able to see the low frequencies are highly attenuated.

## Lowpass Filter
![Lowpass Filter Build](https://github.com/KonradMcClure/SDR_Receiver/blob/master/images/Prototypes/Proto_Rev2_LowpassFilterSmall.jpg)

Our low-pass filter works great. This time I did a sweep from 1kHz to 500kHz. Our intended cutoff frequency was 100kHz, which is shown here to be ~8dB lower than the slower frequencies that make up the roughly-flat line from 1-20kHz. Given that our IF signal is supposed to be 10.7KHz, this should be perfect