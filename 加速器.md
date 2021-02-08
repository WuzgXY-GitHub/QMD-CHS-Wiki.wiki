At the core of Quantum Minecraft Dynamics are the Accelerator Multiblocks. There are many different types: Linear, Synchratron, Beam diverter and decelerator. 
All these do different things, but use the same basic principles and materials. Here we go into the basic principles.

## Cooling
Accelerators need to be cooled as they produce heat. If they overheat while operating, some of the overheating components will explode. To cool an accelerator you need to pipe in a cold coolant and pipe out a hot coolant. Each coolant has a different temperature this determines the minimum temperature your accelerator can reach. Example Liquid helium is 4 Kelvin (K), Liquid Nitrogen is 70 K. The valid coolants and their temperatures can be seen in JEI. To pipe coolant in and out of an accelerator you need at least 2 Accelerator Coolant Vents, one in input mode and one in output mode. The mode can be switched using the nuclearcraft multitool.

## Construction
 All Accelerators are made out of Accelerator Casing require an Energy Port, a input and output Coolant Vents. Inside each accelerator is a connected line of Beam Blocks that the particles will travel through. Around this beam can be 3 different types of component structures: Radio Frequency (RF) Cavities, Dipole Magnets and Quadrupole Magnets. Around these component structures there are coolers to cool the whole accelerator.

### Radio Frequency Cavities
A RF cavity is constructed from RF Cavity blocks of the same type in a ring of 8 around the accelerator beam as shown.
![2020-01-20_10 17 49](https://user-images.githubusercontent.com/8176057/72690434-84496580-3b70-11ea-91c8-0159e16825ad.png)
Rf Cavities cannot be directly next to each other requiring at least a block space between them. RF cavities increase the accelerating voltage of the accelerator and thus the energy of the resulting particle out the end. The accelerating voltage of each Rf Cavity is determined by the type of cavity block the are made of.

### Dipole Magnet
Dipole Magnets are created by placing an Accelerator Electromagnet of the same type above and below a beam and the filling the rest of the 3x3x3 space around that beam with Accelerator yokes. The strength of each dipole is the strength of the electromagnet used to create it.
![2020-01-20_11 29 32](https://user-images.githubusercontent.com/8176057/72691260-2caef800-3b78-11ea-8dfd-2e4aaf162b67.png)
Dipoles bend the path of beams so one must be placed in each corner. Dipoles can not be used in Linear Accelerators.

### Quadrupole Magnet
Quadrupole Magnets are constructed from 4 Accelerator Electromagnets of the same type around a Accelerator Beam as shown.
![2020-01-20_10 18 17](https://user-images.githubusercontent.com/8176057/72690449-a511bb00-3b70-11ea-9ba2-6f521e065df6.png)
Quadrupoles increase the focus (Basically inverse area/confinement) of the particle beam.The focus is used to tell how far a beam can travel. If the beam travels to far in a accelerator it will not output. So more quadrupoles need to be added to compensate the loss in focus. The strength of a quadrupole is determined by the type of electromagnet used to create it.

### Coolers
Each RF cavity block and electromagnet produce heat while operating. To get rid of this heat coolers are placed inside the accelerator. They only work if their required rules are met. These rules are shown on the tool tips of each cooler.
![2020-01-20_10 20 40](https://user-images.githubusercontent.com/8176057/72690464-c5da1080-3b70-11ea-8051-19652d692f87.png)

## Operation


### Power
Hovering over the Power bar (left) of the gui will show you the power stored in the accelerator and the power used by the accelerator when on. 
The power used is P=p/&epsilon; where p is sum of all the components base power and &epsilon; is the average component efficiency. The percentage in brackets is 1/&epsilon; which is how much of the base power is used.

### Heating
There are 2 sources of heating in an accelerator. External heating from the warm environment this depends on where the accelerator is and is always present. And internal heating this heat comes from the components in the accelerator and is only present when the accelerator is turned on.

Hovering over the heat bar (middle) of the gui will show you the heat stored in the accelerator, the cooling rate determined by the coolers in the accelerator, the maximum heating the most heat the accelerator will experience this is the sum of the internal and external heating and the maximum external heating. The external heating is H<sub>e</sub>=0.005A(T<sub>e</sub>-T<sub>a</sub>) where T<sub>e</sub> is the environment temperature usually around 300 K, T<sub>a</sub> is the accelerators temperature and A is the surface area of the accelerator. The maximum External heating is therefore when T<sub>a</sub> = 0 K
The Internal Heating is the sum of all the components blocks heats. Components blocks in invalid structures still make heat.

### Coolant
Hovering over the coolant bar (right) of the gui will show you the amount of coolant stored, the maximum rate coolant will be used and the maximum amount of hot coolant is produced. The Accelerators coolant tanks (both input and output) can be cleared by holding shift in the gui and pressing the button that appears.

### Focus
The resulting focus is calculated using f=f<sub>0</sub>-&alpha;L+|q|B<sub>q</sub> where f<sub>0</sub> is the input beams focus. For a new beam created from an Ion Source the starting focus is shown in the recipe (normally it is 0.2). &alpha; is the beam attenuation rate (this can be seen on Beamlines tool tip), L is the length of the accelerator, q the particles charge and B<sub>q</sub> is the Quadrupole strength of the accelerator which is the sum of the strength of each quadrupole.

