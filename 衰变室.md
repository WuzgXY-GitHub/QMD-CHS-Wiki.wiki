Decay Chambers are where unstable particles decay into other particles.

# Construction
Decay Chambers are constructed exactly the same as [Target Chambers](https://github.com/Lach01298/QMD/wiki/Target-Chamber). 

Empty Target chamber without 3 outputs shown:
![2020-08-13_10 27 47](https://user-images.githubusercontent.com/8176057/90081093-b52cfa00-dd4f-11ea-9181-9797e753fffe.png)

## Detectors 
Like Target Chambers, detectors can be place in Decay Chambers to increase the chambers efficiency. For them to work they need to be place within a certain distance from the Particle Chamber Block shown on their tool tip. Detectors add to the power usage of the decay chamber. **Note**: power is used only when the chamber is running. 
![2020-08-13_10 31 24](https://user-images.githubusercontent.com/8176057/90081243-29679d80-dd50-11ea-8f55-9277286c76e6.png)

## Outputs
Like Target Chambers, the sides the particles come out is dependant on the relative position to the input beam. See [Target Chambers](https://github.com/Lach01298/QMD/wiki/Target-Chamber) for more detail. 


# Operation
Particle beams are feed into the Decay chamber to work. Here is an example:
![2020-08-13_10 38 06](https://user-images.githubusercontent.com/8176057/90081599-186b5c00-dd51-11ea-94fd-c48f59a1908a.png)
A 200 pu/t 30.099 MeV beam of neutrons decays into abeam of protons, electron antineutrinos and electrons each with at 200 pu/t and 10.529 MeV.
To calculate the energy and pu/t of the output beams we use the same process as in the [Target chamber](https://github.com/Lach01298/QMD/wiki/Target-Chamber). First we look at the JEI recipe:
![2020-08-13_10 43 59](https://user-images.githubusercontent.com/8176057/90081944-ec9ca600-dd51-11ea-9557-a02dfe376e22.png)
We see 1 pu of protons, electron antineutrinos  and electrons are released so`n=3` and the energy released is 1.488 MeV so Q=1.488 MeV. So the output energy is E=(E<sub>0</sub>+Q)/n=(30.099 MeV + 1.488 MeV)/3=10.529 MeV which is what we get. For the amount of particles outputted we have a<sub>out</sub>=a<sub>in</sub>a&Sigma; where &Sigma;=min(&sigma;&eta;,1). We are supply 200 pu of neutrons in so a<sub>in</sub>=200, the recipe has a cross section &sigma; of 100% and the chamber has an efficiency &eta; of 100%.  So for the proton beam a=1 thus `200*1*(1.00*1.00)=200` which is what we see.