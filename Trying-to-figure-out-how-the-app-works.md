## Main Class

Let's start off with `JPerf.java`, the main class.

First off, the app will try to get the version of iperf. If it can't run the app in the terminal and if you're on windows, it'll look into the bin folder to see if there's an iperf.exe. (Check issue #1) Otherwise, a Message Dialog will pop up saying that the path is invalid and the app will exit. It'll then do some magic with `iperf -v` to figure out the version, which you can see in the about page. If it can't figure it out, it defaults to 1.0.0 and pops an error message in the console.

Next up is UI. It'll set the Locale to English and try to set the Swing Look & Feel to the default System Look and Feel if it detects you're on a Windows machine. Given the age of SwingX, this looks quite outdated, almost XP like, but it's probably better than the default "Metal" look of Java apps. However, it doesn't do that for other platforms. (Check issue #2) Lastly, it creates a frame which is the window, centers it on the screen and makes it visible.

