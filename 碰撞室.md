Collision Chambers are where you smash particle beams into each other to create new and possibly exotic particles.

# Construction
Collision Chambers are 17 long square prisms of Particle Chamber Casings or Particle Chamber Glass. The ends must be squares of odd size from 3 to 15 across (there no really benefit to go above 11). Down the middle of the long axis must be a line of Particle Chamber blocks. At each end there must be a Particle Chamber Beam Port in input mode. 2 blocks away from each square end, on the horizontals, there must be Particle Chamber Beam Blocks connecting the centre axis to an Particle Chamber Beam Port in output mode. They must also have a Collision Chamber controller and  at least one Particle Chamber Energy Port in the casing.
An Example 7x7x17 Collision Chamber is shown:
![2021-02-04_09 01 05](https://user-images.githubusercontent.com/8176057/106816683-d8ff4600-66c9-11eb-9532-62a2bffe36f1.png)

## Detectors
Detectors can be place in Collision Chambers this increases the efficiency of the chamber which makes reactions more efficient. For them to work they need to be place within a certain distance from the Particle Chamber Blocks (the centre axis) shown on their tool tip. Detectors add to the power usage of the collision chamber. **Note** power is used only when the chamber is running. 

7x7x17 Collision Chamber full of detectors in it:
![2021-02-04_09 25 16](https://user-images.githubusercontent.com/8176057/106817398-ebc64a80-66ca-11eb-94e2-aececd74dcfd.png)


# Operation
Particle beams at the right total energy and focus must be piped into each input port to work. Power must also be supplied.
Here is an example:
![2021-02-04_10 52 47](https://user-images.githubusercontent.com/8176057/106824536-233af400-66d7-11eb-93fb-bd2dd8c730be.png)
Here protons at 90 GeV, 100 pu/t and 9.96 focus are being smashed into antiprotons at 130 GeV, 50 pu/t and 5.96 focus. The total energy of the Collison can be calculated using E<sub>t</sub>=2(E<sub>1</sub>E<sub>2</sub>)<sup>0.5</sup> so 2(90 GeV*130 GeV)<sup>0.5</sup> = 216.333 GeV. This is what is shown in the gui.

The Collison makes glueballs, w + bosons, W - bosons and charmed eta mesons (top 2 outputs then bottom 2 outputs) each at 13.175 GeV, 45 pu/t and 5.28 focus. to calculate these numbers we need to look at the recipe in jei:
![2021-02-04_09 57 30](https://user-images.githubusercontent.com/8176057/106820438-6d1fdc00-66cf-11eb-934e-d694b0cccbd5.png) 
Here we see to do this recipe we must have the total energy in the range 179.997 GeV-269.996 GeV. Which 216.333 GeV is. Hovering over the proton we see it says amount 1 pu, energy 89.999 GeV, focus 5. The energy is irrelevant and is just half the minimum range energy rounded `179.997/2=89.9985`. The amount is also irrelevant. The focus is the minimum focus need for the proton. 

To calculate the energy of the beams outputted we do E=(E<sub>t</sub>+Q)/n where E<sub>t</sub> is the input total energy, Q is the energy released and n is the total amount of particles outputted in the recipe. In our example Q = -163.634 GeV and each of the 4 particle types outputted have an amount of 1 so a total of 4 particles. So `(216.333 GeV+-163.634 GeV)/4=13.175GeV`.

To calculate the amount of pu/t of each particle we make we use a<sub>out</sub>=amin(a<sub>1</sub>,a<sub>2</sub>)&Sigma;<sub>c</sub> where a is the amount said in the recipe in the case of the w + boson it is one (it also one for the other particles). a<sub>1</sub> and a<sub>2</sub> are the amounts of the input beams. &Sigma;<sub>c</sub>=min(&sigma;&eta;(1-|E<sub>1</sub>-E<sub>2</sub>|/(E<sub>1</sub>+E<sub>2</sub>)),1) where &sigma; is the recipe Cross-Section and &eta; is the chambers efficiency. In our case &sigma;=2% and &eta;=5600% so &Sigma;<sub>c</sub>=min(0.02*56(1-|90 GeV-130 GeV|/(90 GeV-130 GeV)),1)=0.916. Then for the W+ boson `1*min(100,50)*0.916=45.8` which is 45 after rounding down. **Note**: that the energy factor in &Sigma;<sub>c</sub> means that having both beams with the same energy i.e. E<sub>1</sub>=E<sub>2</sub> gives you the most particles.

The focus of the output beams is the same as the input beam minus the distance it travelled times the beam attenuation rate.

## Output switching
In the gui the output slots are numbered 1 to 4. 1 at the top left, 2 at the top right, 3 at the bottom left and 4 at the bottom right. **By default** the beam ports on the collision chamber correspond to these like shown:

![output diagram](https://user-images.githubusercontent.com/8176057/106833329-70bf5d00-66e7-11eb-997e-3f80924a856c.png)

This is looking from the top. The black arrows represent the beam ports. The physical location of the port is labelled A to D, the slot the port corresponds to is labelled with its number. The blue arrow is in the positive direction (either positive X or Z depending on the orientation of the collision chamber). Switching the outputs is done by shift right clicking an output port. **It matters which port you click.** Clicking a port will switch the corresponding output slot with the one clock wise of it (red arrow). So in this starting configuration clicking A will change A:2 and B:1. clicking it again will switch it back to A:1,B:2. 

A more complex example: lets say starting in the default configuration (A:1,B:2,C:3,D:4) you want to switch to (A:3,B:2,C:1,D:4). To do this click C, so now (A:1,B:2,C:4,D:3). Then D, so now (A:3,B:2,C:4,D:1). The finally C again.