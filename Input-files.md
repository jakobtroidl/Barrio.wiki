## Surface meshes
The input file format must be an [wavefront](https://en.wikipedia.org/wiki/Wavefront_.obj_file) file containing triangulated surface meshes. The name of each object in the .obj must follow a strict naming convention. 

structure | naming convention | explanation | example
------------ | ------------- | ------------- | ------------
Dendrites | dendriteXXX | dendrite followed by a 3 digit number | dendrite023
Axons | axonXXX | axon followed by a 3 digit number | axon123
Dendritic Mitochondria | Mito_DXXX_YY | mito number YY of dendrite XXX | Mito_D001_01
Axonal Mitochondria | Mito_AXXX_YY | mito number YY of axon XXX | Mito_A015_02
Inhibitory Synapses | Syn_dXXXsYYaZZZbKK_I |inhibitory synapse between dendriteXXX spineYY and axonZZZ boutonKK| Syn_d023s01a054b01_I
Excitatory Synapses | Syn_dXXXsYYaZZZbKK_E |excitatory synapse between dendriteXXX spineYY and axonZZZ boutonKK| Syn_d023s01a054b01_E

### Remarks: 
* all names are case insensitive
* anything additional connected to the object name separated with a _ will be ignored in the names

## Image data (EM or light microscopy)
Must be specified in the .raw file format. Use [ImageJ](https://imagej.nih.gov/ij/) to convert a stack of (.png, .tiff) images into a .raw volume. 



