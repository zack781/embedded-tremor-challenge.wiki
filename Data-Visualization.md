Teleplot is a serial data plotter available via VS Code extensions.

To use teleplot, you start the serial transmission with Serial.begin(baudrate).
To let the machine know to plot data with teleplot, you have to use the Serial.print() function with a string inside formatted as ">graphname:"
To plot, you println the data you want directly under

Ex:
setup()

{

Serial.begin(115200);

}

int data = 0;

loop()

{

data++;

Serial.print(">MyGraph:");

Serial.println(data);

delay(100);

}

That prints a y = x function.


Teleplot also supports sine and cosine functions provided in the math library.
For our project, we would probably just use teleplot to confirm the peaks ourselves on the signal, but won't need it for the final submission as we'll have other indicators.

For data visualization, as we read in the transformed accelerometer data, we need to feed it through some filter to reduce the noise in the signal. We should also find some cutoff points for the max amplitude (that we are interested in) and the minimum amplitude. If some values are too low, then it is most likely unnecessary data. If there is a sudden jump in amplitude, followed by a period of low amplitude, that could indicate a fall.

For the filter, using the N-point moving average would maybe work, and we already have experience programming it.