借助[OC]开放式电脑可以读取加速器的信息，也可以操纵加速器。只需要在加速器的一面墙上放置一个加速器电脑端口，并将电脑连接至端口即可实现操纵。 所有命令都是组件命令；你可以在使用`component.qmd_accelerator.`的lua提示符中进行测试。以下是可用命令。

* isComplete()

返回布尔值。加速器是否完整。

* isAcceleratorOn()

返回布尔值。加速器是否处于开启状态。

* getNumberOfRfCavity()

返回整型变量。加速器中射频腔的数量。

* getNumberOfDipole()

返回整型变量。加速器中双极磁铁的数量。

* getNumberOfQuadrupole()

返回整型变量。加速器中四极磁铁的数量。

* getTemperature()

返回整型变量。加速器的温度。

* getHeatBufferInfo()

返回表格（热量存储（单位：H） `heat_stored`，热量空间（单位：H） `heat_capacity`）。热量缓存的信息。

* getCoolingInfo()

返回表格（冷却液种类 `cooling_fluid`，加速器冷却（单位：H/t） `cooling`，最大冷却液输入 `max_coolant_in`，最大冷却液输出 `max_coolant_out`。冷却的信息。

* getHeatingInfo()

返回表格（加速器组件产热 `internal_heating`，环境产热 `external_heating`，最大环境产热 `max_external_heating`，环境温度 `ambient_temperature`)。热量产出的信息。

* getSizeInfo()

返回表格（X轴长度`x_length`，Y轴长度 `y_length`，Z轴长度 `z_length`，整体体积 `volume`，表面积 `surface_area`。加速器尺寸的信息。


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
