Beam Diverters can change the direction a charged particle beam goes. Doing so the particle beam losses a small amount of energy to synchrotron radiation.

# Construction
Beam Diverters are a 5x5x5 cube of accelerator casing that has a dipole filling the centre. The dipole can also be in the vertical direction. All the same requirements of a accelerator are required. So it must have a Coolant vent in input output mode and an energy port. The Beam Diverters does not need coolers in them. 

Left: is a horizontal Beam Diverter, right a vertical beam diverter
![2020-08-12_20 32 39](https://user-images.githubusercontent.com/8176057/90005736-fafbab00-dcda-11ea-8bca-72922b7196f3.png)


# Operation
To Start the Beam Diverter just give the controller a redstone signal. Like Sycrotrons the input and output beam ports can be selected with a redstone pulse see [Synchrotron](https://github.com/Lach01298/QMD/wiki/Synchrotron-Accelerators) for more detail. 

## Maximum Particle Energy
The Maximum particle energy (in GeV) the Beam Diverter can bend is E<sub>f</sub>=(qB<sub>d</sub>R)<sup>2</sup>/(2m) where q is the particle charge, B<sub>d</sub> is the dipole strength (this depends on what electromagnet you use), R is the Beam diverters effective radius (this by default is 100 but can be set in the configs) and m is the mass of the particle in MeV/c^2.

## Particle Energy loss
The amount of Energy lost by a particle bent in the Beam Diverter is E<sub>loss</sub>= Eq<sup>2</sup>/(6m<sup>4</sup>R<sup>2</sup>)  
Note: the energy loss only occurs when the beam is bent if it goes straight through no energy is lost.

## Focus 
The Beam Focus is lost like in Accelerators so make sure that the Focus is high enough to get through the beam diverter.


