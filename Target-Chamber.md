Target Chambers are where you smash particle beams into a fixed target of material to induce nuclear reactions.

# Construction
Target Chambers are a Cubes of Particle Chamber Casings or Glass. They can be any odd size from 3 to 9 across. They must have only one Particle Chamber Beam Port in input mode but can have from 0 to 3 Beam Ports in output mode. They must have Particle Chamber Energy Port  and can have the option of Particle Chamber ports for piping items in and out . In the centre there must be a Particle Chamber Block connected to any Beam Ports via a line of Particle Chamber Beams. 
Empty 5x5x5 Target chamber without outputs shown:
![2020-08-12_20 58 39](https://user-images.githubusercontent.com/8176057/90007758-a65a2f00-dcde-11ea-9ed5-cc751c77ff79.png)

## Detectors
Detectors can be place in Target Chambers this increases the efficiency of the chamber which speeds up the process of converting items and can make reactions more efficient. For them to work they need to be place within a certain distance from the Particle Chamber Block shown on their tool tip. Detectors add to the power usage of the target chamber. **Note** power is used only when the chamber is running. 

5x5x5 Target chamber with one output Beam Port, one Particle Chamber Port and detectors in it:
![2020-08-12_21 03 30](https://user-images.githubusercontent.com/8176057/90008368-8d05b280-dcdf-11ea-8018-8c237685abf6.png)

## Outputs
There can be 0 to 3 output beams depending on how the Target Chamber is constructed. The Position the outputs is in relation to the input. This determines which beam comes out of which Beam Port. The beams come out 1 to 3 clockwise from the top and correspond top to bottom in the Gui of the Target Chamber. But this can be switched by shift right clicking one of the 2 side beam ports with the multitool. The middle output beam will always come out the back.

7x7x7 Target Chamber with 3 outputs:
![2020-08-12_21 16 41](https://user-images.githubusercontent.com/8176057/90009285-21244980-dce1-11ea-8cdc-bd9f53d47e31.png)


# Operation
Particle beams at the right energy must be piped into the Target chamber to work. Here is an example:
![2020-08-12_21 49 59](https://user-images.githubusercontent.com/8176057/90012007-ea9cfd80-dce5-11ea-90dd-696ccbf3958d.png)
A 100 pu/t 10.711 GeV proton beam is being smashed into a Lead Ingot this produces a beam of Protons and Antiprotons each at 92 pu/t 2.065 GeV. It is converting the Lead Ingot into a Lead Spallation Waste. The focus of the output beams is the same as the input beam minus the distance it travelled times the beam attenuation rate. To calculate how much the pu/t and energy of the output beams we need to look at the recipe in JEI.
![2020-08-12_21 31 28](https://user-images.githubusercontent.com/8176057/90010459-38643680-dce3-11ea-9964-3c28a4388924.png)
We can see that 1 pu of protons and 1 pu of antiprotons is made. The cross-section of the reaction is 10% and the energy released is -6.58 GeV. To calculate the energy of the beams outputted we do E=(E<sub>0</sub>+Q)/n where E<sub>0</sub> is the input particle energy, Q is the energy released and n is the total amount of particles outputted in the recipe. In this example we have 1 proton and 1 antiproton so the amount of particles outputted is n=2. Using the formula we get (10.711 GeV + -6.58 GeV)/2 = 2.0655 GeV which is approximately the 2.065 GeV we see. 

To calculate the amount of pu/t each beam has, we use a<sub>out</sub>=a<sub>in</sub>a&Sigma; where a<sub>in</sub> is the amount of particles inputted, a is the amount said in the recipe and &Sigma;=min(&sigma;&eta;,1). &sigma; is the recipe Cross-Section and &eta; is the chambers efficiency. In our case for the antiproton beam we have a=1 so`100*1*(0.1*9.25)=92.5` which rounded down is 92 pu/t. **Note**: that &Sigma; is capped at one. This is a very important fact when making particle multipliers it means that you can only get more pu/t out than you put in if you have a recipe that outputs more than one particle unit i.e a>1. Our example does not, so we can't make more than protons than we put in.
