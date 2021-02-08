Quantum Minecraft Dynamics has Crafttweaker (CT) integration for almost all machines, recipes and processes. On this page is the current list of methods and how to use them.

# Syntax
Since Particles Stacks have more than just an amount associated with them the syntax about that data is slightly different than with Item and Fluid stacks in Normal CT. 

In CT item stacks and fluid stacks are defined by objects like `<minecraft:stick>` or `<liquid:water>`. There is then a operator on the object like `*` to modify it. An example is `<minecraft:stick>*12` this changes the itemstack to have 12 items. This is same for fluidstacks.

For particle stacks the syntax is like `<particle:proton>`. But there are more operators to change the different types of data about the particle stacks. The operator `*` still exist and it does change the amount i.e particle units. But there is also `^` which changes the Energy of the stack and `~` which changes the focus of the stack. By Itself `<particle:electron>` means a particle stack of electrons with 1 pu and a energy of 0 keV and focus 0 (electron, 1 pu, 0 keV, 0). `<particle:electron>^1000` means (electron, 1 pu, 1000 keV, 0) and `<particle:electron>~4.2` means (electron, 1 pu, 0 keV, 4.2). Combining all the data together is like `((<particle:electron>*50)^1000)~4.2` which means (electron, 50 pu, 1000 keV, 4.2). Note each time the operation is applied to the thing in () without the () it applies the operator to the numbers which is very different e.g. `1000~4.2 = 10004.2`

The rest of the syntax is just like normal Nuclearcraft CT integration e.g null means a empty stack etc.

Notation is the same system as Nuclearcraft. Variables in {} are optional

# Methods

## Ore leacher

* mods.qmd.ore_leacher.addRecipe(IIngredient inputItem,IIngredient inputFluid1, IIngredient inputFluid2, IIngredient inputfluid3, IIngredient outputItem1, IIngredient outputItem2, IIngredient OutputItem3, {double timeMultiplier, double powerMultiplier, double processRadiation})
* mods.qmd.ore_leacher.removeAllRecipes()
* mods.qmd.ore_leacher.removeWithOutput(IIngredient outputItem1, IIngredient  outputItem2, IIngredient  outputItem3)
* mods.qmd.ore_leacher.removeWithInput(IIngredient inputItem, IIngredient inputFluid1, inputFluid2, IIngredient inputFluid3)

### Examples 
`mods.qmd.ore_leacher.addRecipe(<ore:oreUranium>, <liquid:nitric_acid>*16, <liquid:water>*20, <liquid:sulfuric_acid>*16, <ore:dustUranium>*3,<ore:dustCopper>*2,<ore:dustChromium>, 1.0, 5.0, 0.001);`


## Irradiator
* mods.qmd.irradiator.addRecipe(IIngredient inputItem, IIngredient outputItem , {double timeMultiplier, double powerMultiplier, double processRadiation}) 

**Note**: powerMultiplier doesn't do anything.

* mods.qmd.irradiator.removeAllRecipes() 
* mods.qmd.irradiator.removeWithOutput(IIngredient outputItem)
* mods.qmd.irradiator.removeWithInput(IIngredient inputItem)

## Target Chamber
* mods.qmd.target_chamber.addRecipe(IIngredient inputItem, IIngredient inputParticle, IIngredient outputItem, IIngredient outputParticle1, IIngredient outputParticle2, IIngredient outputParticle3, long maxEnergy, double crossSection, {long energyReleased, double processRadiation})
* mods.qmd.target_chamber.removeRecipeWithInput(IIngredient inputItem, IIngredient inputParticle)
* mods.qmd.target_chamber.removeAllRecipes()

### Examples 
`mods.qmd.target_chamber.addRecipe(<ore:ingotGold>, ((<particle:tau>*10000000)^50000)~2.0, <minecraft:diamond>, <particle:positron>*2, <particle:higgs_boson>, <particle:electron>*2, 53000, 0.53, -20000, 0.001);`

**Note**: the input particles amount is the amount of particles needed to convert the item, Its energy is the minimum energy and its focus is the minimum focus. The output particles amount is the max amount/t released per input particle/t. The convention(i.e not required but recommended) is that positive particles are in outputParticle1, neutral particles in outputParticle2 and negitive particles in outputParticle3. This is because outputParticle2 can't be steered so will always come out the back of the chamber.

## Decay Chamber
* mods.qmd.decay_chamber.addRecipe(IIngredient inputParticle, IIngredient outputParticle1, IIngredient outputParticle2, IIngredient outputParticle3, double crossSection, {long energyReleased, double processRadiation, long maxEnergy})
* mods.qmd.decay_chamber.removeRecipeWithInput(IIngredient inputParticle)
* mods.qmd.decay_chamber.removeAllRecipes()

### Examples 
`mods.qmd.target_chamber.addRecipe(<particle:tau>, <particle:electron_antineutrino>, <particle:tua_neutrino>, <particle:electron>, 0.5)`

**Note**: the input particles its energy is the minimum energy and its focus is the minimum focus. The output particles amount is the max amount/t released per input particle/t. The convention(i.e not required but recommended) is that positive particles are in outputParticle1, neutral particles in outputParticle2 and negitive particles in outputParticle3. This is because outputParticle2 can't be steered so will always come out the back of the chamber.

## Beam Dump
* mods.qmd.beam_dump.addRecipe(IIngredient inputParticle, IIngredient outputFluid, {long maxEnergy})
* mods.qmd.beam_dump.removeRecipeWithInput(IIngredient inputParticle)
* mods.qmd.beam_dump.removeAllRecipes()

### Examples 
`mods.qmd.beam_dump.addRecipe(<particle:higgs_boson>^50000, <liquid:water>, 100000);`


## Ion Source

* mods.qmd.accelerator_source.addRecipe(IIngredient inputItem, IIngredient outputParticle)
* mods.qmd.accelerator_source.removeRecipeWithInput(IIngredient inputItem)
* mods.qmd.accelerator_source.removeAllRecipes()

### Examples
`mods.qmd.accelerator_source.addRecipe(<minecraft:iron_hoe>, ((<particle:pion_plus>*30)^500)~0.2);`

**Note**: the input items durability is used up at 1 per second if the item does not have a durability it will never be used up. The output particles amount is the particle units released per tick, its energy is the starting energy of the particles and its focus is the starting focus of the particles.

## Accelerator cooling
* mods.qmd.accelerator_cooling.addRecipe(IIngredient inputFluid, IIngredient outputFluid , int heatRemoved) 
* mods.qmd.accelerator_cooling.removeAllRecipes() 
* mods.qmd.accelerator_cooling.removeWithOutput(IIngredient outputFluid)
* mods.qmd.accelerator_cooling.removeWithInput(IIngredient inputItem)

### Examples
`mods.qmd.accelerator_cooling.addRecipe(<liquid:liquid_neon>, <liquid:neon>*64,1000);`

**Note**: the temperate the accelerator cools to is dependent on the temperature of the input fluid! 

# Particles
Here is a list of the names of particle in QMD:

| Quarks       |                |                 |                   |               |                  |
|--------------|----------------|-----------------|-------------------|---------------|------------------|
| up_quark     | down_quark     | charm_quark     | strange_quark     | top_quark     | bottom_quark     |
| antiup_quark | antidown_quark | anticharm_quark | antistrange_quark | antitop_quark | antibottom_quark |


| Leptons  |          |         |                       |                   |                  |
|----------|----------|---------|-----------------------|-------------------|------------------|
| electron | muon     | tau     | electron_neutrino     | muon_neutrino     | tau_neutrino     |
| positron | antimuon | antitau | electron_antineutrino | muon_antineutrino | tau_antineutrino |

| Bosons |       |               |                       |             |
|--------|-------|---------------|-----------------------|-------------|
| photon | gluon | w_plus_boson  | z_boson               | higgs_boson |
|        |       | w_minus_boson |                       |             |


| Baryons    |             |
|------------|-------------|
| proton     | neutron     |
| antiproton | antineutron |


| Nuclei/Ions  |            |            |           |           |
|--------------|------------|------------|-----------|-----------|
| deuteron     | triton     | helion     | alpha     | boron_ion |
| antideuteron | antitriton | antihelion | antialpha |           |


| Mesons |  |  |
|-|-|-|
| pion_plus | kaon_plus | eta |
| pion_naught | kaon_naught | eta_prime |
| pion_minus | antikaon_naught | charmed_eta |
|  | kaon_minus | bottom_eta |

| Other    |   |
|----------|---|
| glueball |   |




## Adding Custom Particles
For full adding of custom particles You will need contenttweaker also installed.

For adding a custom particle the addParticle method must be triggered in preinit for it not to have any errors this is done by creating a separate script that has '#loader preinit' at the top. In this script add your particles with:

* mods.qmd.particle.addParticle(String custom_name, String textureLocation, double mass, double charge, double spin, { boolean weakCharged, boolean coloured})

The texture location is in \resources\contenttweaker\textures\particles\ plus the textureLocation e.g 'particle.png'
Once created your particle can be used in other scripts via <particle:custom_name>

For setting the in game name and description it can be done by a .lang file in \resources\contenttweaker\lang\ with the variables : qmd.particle.custom_name.name and qmd.particle.custom_name.desc

Other information can be add to the particle after creation like what component particles it is made of:

* mods.qmd.particle.addComponentParticle(IIngredient particle, IIngredient componentParticle)

or what its antiparticle is (otherwise it is its own antiparticle):

* mods.qmd.particle.addAntiParticle(IIngredient particle, IIngredient antiParticle)

### Example
If you wanted to add a uranium 238 ion and its antiparticle you could do:

In one script:

```
#loader preinit

mods.qmd.particle.addParticle("u_238_ion", "uranium_238_ion.png", 221740.92, 1.0, 0.0);        

mods.qmd.particle.addParticle("a_u_238_ion", "antiuranium_238_ion.png", 221740.92, -1.0, 0.0);
```

In another script:

```
mods.qmd.particle.addComponentParticle(<particle:u_238_ion>, <particle:proton>*92);
mods.qmd.particle.addComponentParticle(<particle:u_238_ion>, <particle:neutron>*146);
mods.qmd.particle.addComponentParticle(<particle:u_238_ion>, <particle:electron>*91);

mods.qmd.particle.addComponentParticle(<particle:a_u_238_ion>, <particle:antiproton>*92);
mods.qmd.particle.addComponentParticle(<particle:a_u_238_ion>, <particle:antineutron>*146);
mods.qmd.particle.addComponentParticle(<particle:a_u_238_ion>, <particle:positron>*91);

mods.qmd.particle.addAntiParticle(<particle:u_238_ion>, <particle:a_u_238_ion>);
```

# Advanced features
Other things you can do in a script is access some parameters of 
ParticleStacks:

* <particle:name>.definition
* <particle:name>.NAME
* <particle:name>.displayName
* <particle:name>.meanEnergy
* <particle:name>.amount
* <particle:name>.focus


or Particles via:

* <particle:name>.definition.NAME
* <particle:name>.definition.displayName
* <particle:name>.definition.mass
* <particle:name>.definition.charge
* <particle:name>.definition.spin