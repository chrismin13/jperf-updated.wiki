## Main Class

Let's start off with `JPerf.java`, the main class.

First off, the app will try to get the version of iperf. If it can't run the app in the terminal and if you're on windows, it'll look into the bin folder to see if there's an iperf.exe. (Check issue #1) Otherwise, a Message Dialog will pop up saying that the path is invalid and the app will exit. It'll then do some magic with `iperf -v` to figure out the version, which you can see in the about page. If it can't figure it out, it defaults to 1.0.0 and pops an error message in the console.

Next up is UI. It'll set the Locale to English and try to set the Swing Look & Feel to the default System Look and Feel if it detects you're on a Windows machine. Given the age of SwingX, this looks quite outdated, almost XP like, but it's probably better than the default "Metal" look of Java apps. However, it doesn't do that for other platforms. (Check issue #2) Lastly, it creates a frame which is the window, centers it on the screen and makes it visible.

## ui.JPerfUI

This class has all the code for the JPerf UI of the frame that was created above. During initialization, it sets up and restores the values from the config of the menu and its options, the toolbar which is the 5 buttons in their buttonContainer (Run, Stop) and slrContainer (Save, Load, Restore Defaults), the Scroll Pane which are the properties on the left and the Center Panel which is a Split Pane and has the graph panel and console output panel. Afterwards, the chart panel starts and a couple more options, like size, visibility and focus are set.

## ui.chart

Everything in this package is about the ChartPanel that is rendered in the Split Pane.
### AbstractChartPanel
An abstract JPanel type of class with some extra methods for the JPanel object.
### IPerfChartPanel
The chart panel we actually see. It extends AbstractChartPanel. It contains all the info about the graph, size, time, colors, proportions. Each line's data is stored inside a SeriesData object, which is a private class and contains info for the location using the Swing object XYSeries, the color and other values, like jitter and bandwidth.

I'll take a look at this class more later.
### SeriesColorGenerator
Wheeee colors! More specifically, the colors you can have are Green, Red, Yellow, Blue, Gray, Magenta, White and Orange in that particular order. There's also a method to get the nextColor and to reset. This all uses the java.awt.Color class, so there's also a few more if I want to expand it in the future, but for now 8 colors should be enough...

## So, where's the Client and Server sections?

I noticed we didn't mention those in the JPerfUI initialization and they also don't show up in the design tab. So I believe they're the FormLayoutBuilder and FormLayoutColumn classes:

### ui.FormLayoutColumn

Just a simple class that stores data in some variables that can be accessed from a single object. It includes: an Alignment Enum (Left, Right, Fill, Center), width integer and grow boolean.

### ui.FormLayoutBuilder

Seems like this is an object that holds all the data needed to generate the JPanel which contains the Client and Server fields at the top. To create it, you can give a number of columns and/or FormLayoutColumns, 