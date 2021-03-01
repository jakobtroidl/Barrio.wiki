## Surface meshes
The input file format must be an [wavefront](https://en.wikipedia.org/wiki/Wavefront_.obj_file) file containing triangulated surface meshes. The name of each object in the .obj must follow a strict naming convention to load the dataset. 

structure | naming convention | explanation | example
------------ | ------------- | ------------- | ------------
Dendrites | dendriteXXX | dendrite followed by a 3 digit number | dendrite023
Axons | axonXXX | axon followed by a 3 digit number | axon123
Dendritic Mitochondria | Mito_DXXX_YY | mito number YY of dendrite XXX | Mito_D001_01
Axonal Mitochondria | Mito_AXXX_YY | mito number YY of axon XXX | Mito_A015_02
Inhibitory Synapses | Syn_dXXXsYYaZZZbKK_I |inhibitory synapse between dendriteXXX spineYY and axonZZZ boutonKK| Syn_d023a01a054b01_I
Excitatory Synapses | Syn_dXXXsYYaZZZbKK_E |excitatory synapse between dendriteXXX spineYY and axonZZZ boutonKK| Syn_d023a01a054b01_E

### Remarks: 
* all names are case insensitive
* anything additional connected to the object name separated with a _ will be ignored in the names

## EM image data
Must be specified in the .raw file format


# Metafile (.hvgx)
* sg, vast_id, flags, r,g,b, pattern1, r2, g2, b2, pattern2, anchorx, anchory, anchorz, parent_id, child_id, previous_sibiling_id, next_sibiling_id, collapsed, bboxx1, bboxy1, bboxz1, bboxx2, bboxy2, bboxz2, voxels, type, object_id, name
    * What do all these ids, parent-child relations mean? 
    * Why do you have tree-like structures?


* **glycogen:** gc, ID, x, y, z, diameter, name
* **mitochondria:** mt, hvgxID, parentID, ... (?)
* **bouton:** bo, id, vesicleNo, volume, surfaceArea, axon_id, name, is_terminal_branch, is_mitochondrion
* **spine:** sp, id, psd_area, volume, dendrite_id, does_form_synapse, with_apparatus, has_glia_nearby, spine name
* **dendrite:** dn, id, function (0:ex,1:in), abs_node_id, name
* **axons:** ax, id, function (0:ex,1:in), is_mylenated, abs_node_id, name
* **abstract edges** ae: axon_idx, dentride_idx
* **abstract nodes** an:  
* **synapse volume nodes** vn: avg_vtx_x, avg_vtx_y, avg_vtx_z, 1, 0, 1, 1, name



