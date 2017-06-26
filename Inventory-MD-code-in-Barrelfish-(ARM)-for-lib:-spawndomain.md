# spawndomain 
**(it has arch directory)**
* the way to load elf image
  * different binary loaded
  * different section header type
* the way to setup dispatcher registers
* use spawn_setup_vspace() to call vspace_create() to setup vspace, different VNode type to create in memory\
* use spawn_determine_cputype() to return cpu type of the image 