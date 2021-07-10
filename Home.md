# Index

- [Opening a VFX](#opening-a-vfx)
  - [General documentation](#general-documentation)
- [VFX interface](#vfx-interface)
- [Example](#example)

----

# Opening a VFX

1. Click on **Add VFX**. 

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/add-vfx.png)

2. Using the newly opened file explorer, navigate to the desired folder. To open a VFX, select it, then click on **OK** at the bottom left of the panel. To create a VFX, type its name in the text field at the bottom of the panel, then click on **OK**.

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/vfx-explorer.png)

# VFX Interface

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/vfx-ui.png)

* **Capacity**:

The number of particles. Note: Will be set to the smallest multiple of 32 that is greater than the supplied value.

* **Life min/max**:

The minimum and maximum lifetime of a particle, in seconds. Whenever a particle is instantiated, its life is set to a number randomly picked in this interval.

* **Spawn rate**:

The number of particles to spawn per second. The total number of particles will not excess capacity.

***

* **Particle attributes**:

Add a particle attribute of some type. Each particle attribute translate to a field in the **Particle_t** structure exposed in shaders.
Click on the type to change it. Click on the text input field to set attribute name. Click on ➖ to remove the attribute.


