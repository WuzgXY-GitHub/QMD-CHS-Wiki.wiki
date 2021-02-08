Synchrotron Accelerators accelerate particles put into them to much higher energies.

# Construction
Synchrotron Accelerators are a square torus of Accelerator Casings or Glass that must be 5 wide. Like all Accelerators they require a Coolant vent in input and output modes and an Energy Port. There must be a continuous ring of Accelerator Beams down the centre, as shown below. Any Beam Port must be placed on the same level as the beam ring and there must be a beam block connecting it to the beam ring. At each corner and beam port intersection there must be a dipole magnet.

Pictured is a empty Synchrotron Accelerator without dipoles.
![2020-08-12_17 42 58](https://user-images.githubusercontent.com/8176057/89988737-4efa9580-dcc3-11ea-8c51-364f32beb9c4.png)

With dipoles.
![2020-08-12_17 50 51](https://user-images.githubusercontent.com/8176057/89989553-6f771f80-dcc4-11ea-9c99-713567460793.png)

With an extra beam port in the middle
![2020-08-12_19 11 07](https://user-images.githubusercontent.com/8176057/89997634-bcacbe80-dccf-11ea-8041-af36bfd5834d.png)


Inside the Accelerator there can be 3 types of structure A Radio Frequency (RF) Cavity, a Quadrupole Magnet or a Dipole Magnet.



# Operation
A Synchrotron Accelerator functions the same as any other accelerator requiring power and coolant. It requires an existing particle beam to be pipe in at a minimum energy of 5 MeV (by default). Synchrotrons can have multiple beam ports but only one can be an input and output at any given time. A redstone pulse applied to a beam port will make that beam port the active beam port. What it switches to (either output or input) can be controlled by shift right clicking the beam port with the multitool. Just like the Linear Accelerator a redstone signal applied to the controller will turn it on and the output particle energy will be the (redstone strength)/15 of the maximum particle energy. See [Linear Accelerator](https://github.com/Lach01298/QMD/wiki/Linear-Accelerators) for more detail 


## Particle Energy
The resulting Particle Energy is more complicated to figure out than a Linear Accelerator the energy is limited by 2 factors whichever factor is smaller will be the maximum particle output energy E<sub>max</sub>=min(E<sub>f</sub>,E<sub>r</sub>). These factors are from the dipole field strength and the synchrotron radiation losses. 
 
The maximum energy (in GeV) from the dipole strength is E<sub>f</sub>=(qB<sub>d</sub>R)<sup>2</sup>/(2m) where q is the particles charge, B<sub>d</sub> is the dipole strength which is the sum of the strengths of the dipoles, R is the radius of the synchrotron and m is the mass of the particle in MeV/c^2.
For heavy particles like the proton this is the major concern.

The maximum energy (in GeV) from the Radiation losses E<sub>r</sub>=m(3VR/|q|)<sup>0.25</sup> where V is the accelerator's voltage (in kV).
For light particles like the electron this is the major concern.

# Synchrotron Ports 
Synchrtron accelerators can have one special port installed an Accelerator Sychrotron Port. This port lets out synchrton radiation (High energy photons). The same potion rules as beam ports apply to Synchrtron ports. The amount of pu/t of photons produced is equal to the amount of pu/t of particles going through the synchrotron, the focus is the same as the particles going through the synchrotron and the energy (in MeV) is E<sub>s</sub>=E<sup>3</sup>/(2&pi;R(1000m)<sup>3</sup>) where E is the energy (in MeV) of the particle outputted by the synchrotron. Therefore light particles like electrons are the best to use.

Synchrotron Port set up
![2020-08-12_20 19 42](https://user-images.githubusercontent.com/8176057/90004624-48771880-dcd9-11ea-834e-64d3040c1908.png)
