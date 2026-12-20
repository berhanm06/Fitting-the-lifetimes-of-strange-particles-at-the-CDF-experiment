# Fitting the lifetimes of strange particles by reconstructing decays from proton-antiproton collisions at the CDF experiment

Some code from a computing project I did in 2nd year. Some of it is mine and some is by the University of Oxford.
Most of it is just a bunch of classes needed to do the data analysis + event reconstruction but I also added some code I used to make some of the graphs I used in my final project writeup.

The data file cdf.dat contains all the CDF data I used for this project.

The classes folder has a bunch of classes made for taking the data from the CDF file given with the project (CdfDataFile) for each event (CdfEvent) and recording track parameters (CdfTrack) to then be plotted as helical paths (Helix).
Using these paths we find intersections where a particle has decayed and we can use the information from its decay products to find out lots of properties about the original particle, including mass and lifetime (Vertex).
Using the analyses classes K0SAnalysis and LambdaAnalysis we can find probable K-short mesons and Lambda baryons and plot their recorded masses and lifetimes using the Histogram class.
In my final writeup the masses agreed with the world average very well.
The Loop class is just used so you can loop over all events in the CDF data file and the Analysis class is an abstract class which K0SAnalysis and LambdaAnalysis are subclasses of.

Unrelated to my project, I also created a class named EventDisplay.
This class takes the data from an event and plots the detected helical tracks in 2/3 dimensions.
Given certain cuts to the momentum or impact parameter you can highlight tracks that make the cut or choose not to display the tracks that don't make the cut (I'll add some plots and the code I used to make them when I can).

The tests folder just contains some tests I used to plot helical tracks or plots of the mass/lifetime of the particles I was looking for (I'll also add these plots when I can).
I also performed a chi-squared fit of the lifetimes to an exponential distribution to find an estimate of the mean lifetime and the plot of the chi-squared value can be found in CO03_tests4.
My estimated mean lifetimes were around two standard deviations away from the expected results, which isn't great, but showed I was on the right track in terms of making the right cuts.
I also really need to add comments to my tests, I was making them on the fly so please forgive me for the terrible practice if you don't have any idea what I'm doing.

I have added comments if the code is not made by me but just to reiterate, the code **I** made is listed below:
* EventDisplay.m
* Helix.m
* K0SAnalysis.m
* LambdaAnalysis.m
* Vertex.m
* All tests

Everything else is credited to the University of Oxford.

<br/>

*(30/09/26) I've added my report and logbook to this repo but the logbook is especially dense to read since I was dumping most of my code in each section so I'll try and add diagrams and their code later and hopefully then I can remove the logbook and this text...*

<br/>

Some diagrams:

<img width="412" height="300" alt="image" src="https://github.com/user-attachments/assets/5fe1360f-d377-46c9-b8fd-43b238155c3e" />
<img width="401" height="303" alt="image" src="https://github.com/user-attachments/assets/5271936f-21a8-4222-a991-6f3146973fbc" />

Using EventDisplay to highlight tracks with a larger transverse momentum (p<sub>T</sub> ≥ 0.75 GeV/c) in red.

<br/>

<img width="410" height="304" alt="image" src="https://github.com/user-attachments/assets/96057c65-333e-47dc-9ec4-3036b670e372" />
<img width="392" height="307" alt="image" src="https://github.com/user-attachments/assets/5b005a9b-c7b1-4d60-9766-bb259826ba97" />

Using EventDisplay to highlight tracks with a larger impact parameter (d<sub>0</sub> ≥ 2 cm) in red.
