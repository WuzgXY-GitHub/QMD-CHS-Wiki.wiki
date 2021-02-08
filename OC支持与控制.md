Open computers can be used to read information from and control accelerators. to use OC with accelerators simply place a Accelerator Computer Port in the wall of the accelerator and hook a computer up to it. All commands are component commands. you can test them out in the lua prompt using `component.qmd_accelerator.` Here is what commands are available. 

* isComplete()

Returns Boolean. Returns if the accelerator is complete else false.

* isAcceleratorOn()

Returns Boolean. Returns if the accelerator is on else false.

* getNumberOfRfCavity()

Returns Integer. Returns the number of RF cavities in the accelerator.

* getNumberOfDipole()

Returns Integer. Returns the number of dipole magnets in the accelerator.

* getNumberOfQuadrupole()

Returns Integer. Returns the number of quadrupole magnets in the accelerator.

* getTemperature()

Returns Integer. Returns the temperature of the accelerator.

* getHeatBufferInfo()

Returns Table with (stored_heat, heat_capacity). Returns information about the heat buffer. The amount of heat stored and it capacity.

* getCoolingInfo()

Returns Table with (cooling_fluid, cooling, max_coolant_in, max_coolant_out). Returns information about the cooling. The coolant name, cooling H/t and the maximum coolant in and out.

* getHeatingInfo()

Returns Table with (internal_heating, external_heating, max_external_heating, ambient_temperature). Returns information about the Heating. The heating from accelerator components, the heating from the environment, the maximum heating from the environment and the ambient enviroment temperature.

* getSizeInfo()

Returns Table with (x_length, y_length, z_length, volume, surface_area). Returns information about the size of the accelerator.


* getBeamInfo()

Returns Table with (beam_length, beam_radius). Returns information about the beamline in the accelerator.

* getEnergyInfo()

Returns Table with (energy_required, energy_stored, energy_capacity, energy_efficiency).Returns information energy of the accelerator.how much rf/t, how much rf stored, how much rf it can store and the overall energy efficiency of the accelerator.

* getStats()

Returns Table with (accelerating_voltage, dipole_strength, quadrupole_strength, input_particle_min_energy).Returns information statsistics of the accelerator. Its accelerating voltage in kV, its dipole strength, its quadrupole strength and the minimum energy that a particle requires to be but into the accelerator in keV.

* hasParticle()

Returns Boolean. True if the accelerator has a particle stack

* getInputParticleInfo()

Returns Table with (type, amount, energy, focus). Returns input particle stack parameters. The name of the type the particles, the pu/t of the particles, the energy of the particles in keV and the focus of the particle. **Note**: this is the particles inputted to the accelerator.

* getOutputParticleInfo()

Returns Table with (type, amount, energy, focus). Returns output particle stack parameters. The name of the type the particles, the pu/t of the particles, the energy of the particles in keV and the focus of the particle. **Note**: this is the particles outputted from the accelerator this is seen in the accelerator gui.

* getSynchrotronParticleInfo()

Returns Table with (type, amount, energy, focus). Returns synchrotron ports particle stack parameters. The name of the type the particles, the pu/t of the particles, the energy of the particles in keV and the focus of the particle.

* getParticleInfo()

Returns Table with (type, mass, energy, charge, spin, interacts_with_em, interacts_with_weak, interacts_with_stong). Returns information about the particle in the accelerator. The name of the particle, mass in MeV/c^2, charge, spin, does it interact via the electromagnetic force, does it interact via the weak force, does it interact via the strong force.

* hasIonSource()

Returns Boolean. Returns if the accelerator has an ion source. 

* getIonSourceInfo()

Returns Table with (source_item, particle_type, amount, energy, focus). Returns information about the ion source. The name of the source item, the name of the particle the item produces, the pu/t it makes, the initial energy of the particles, the initial focus of the particle.

* setEnergyPercetage(int energyPercentage)

Returns Integer. Changes the output particle energy to this percentage of the max energy (For decelerators it outputs the opposite percentage e.g. 15% -> 85% output energy). Can only be between 5 and 100 inclusive or 0 to turn of accelerator entirely. For beam diverters this only turns it on/off. Returns what the EnergyPercetage setting was set to.")

* getEnergyPercetage()

Returns Integer. Returns the energyPercentage setting.

* setComputerControlled(boolean computerControlled)

Returns boolean. Turns computer controlled mode on/off. With this on accelerator controller ignores redstone. T=Returns what it was set to. 

* isComputerControlled()

Returns Boolean. Returns if accelerator is in computer controlled mode

* isBeamPort(int x, int y, int z)

Returns Boolean. Returns if position (x,y,z) is a beam port.

* swichBeamPort(int x, int y, int z)

Returns Boolean. Returns if the beam port at (x,y,z)  mode was switched.

* getBeamPortMode(int x, int y, int z)

Returns string. Returns beam port at (x,y,z) mode. Returns `invalid` if invalid beam port otherwise either `input`, `output` or `disabled`.

* getBeamPortSwitchMode(int x, int y, int z)

Returns String. Returns beam port at (x,y,z) switch mode. Returns `invalid` if invalid beam port otherwise either `input` or `output`.
