I see 3 different ways to compile the visual information gathered along the way: occupancy grid, truncated signed distance function, graph of views. In any case, the solution should: be dynamic (allow adding and removing information), be compact (not grow unnecessarily), allow loop-closure detection, allow easy visualization. Optionally, it should: allow global optimization.

## Summary
I guess the bottom-line is: graphs of views (3) solve the problem more completely (but might use more resources, and do not directly support visualization) while the other two solutions (1,2) are closer to visualization but do not guarantee a globally consistent mapping. In a world where every bit of computational power matters, then (1,2)>3. If drift is not much of a problem, then (1,2)>3. Otherwise, 3>(1,2).

# Occupancy grid, used at Onera, seems good enough
This is the simplest one ? It is octree-based and stores occupancy probabilities.
* Dynamic: octrees are not the best solution for storing dynamic information, but they still can be used. I guess if I had to do it, I would add an age field to the nodes and pass through the tree from time to time to delete nodes that haven't been updated in a while. This means the tree would not always be in an up-to-date state, but I suspect the visual glitches this would cause will be unimportant. Adding elements is readily supported.
* Compact: this is the big plus. No information is duplicated, and almost no useless information is stored.
* Loop-closure: detecting loop closure requires that the odometry module work with an image rendered from the octree at the current estimated position of the camera, rather than using the last registered image.
* Visualization: if binary occupancy is used, then visualization is immediate. If probabilities are used, then the octree must be traversed in order to threshold the probabilities.
* Global opt: are not possible. One can only hope that the dynamic insertions and removals will somehow produce a globally stable and dependable result.
* Options: spatial queries are built-in.

# TSDF, used in KinectFusion for instance and the result is pretty neat. They basically are occupancy-probability grids, but the update rules are different.
* Visualization: the iso-surface must be extracted for visualization.
* Options: the iso-surface is watertight. It contains neighborhood information, and can be used, for instance, for virtual reality purposes.

# Graph of views, as used by Mathieu Labbé and many others (like LSD-SLAM).
* Compact: they duplicate information because the different views necessarily overlap.
* Loop-closure: loop-closure requires that the newly acquired image be compared to a number of stored views. This operation might be time-critical, but loop-closures do not have to be performed very often.
* Visualization: is not direct. A scene must be rendered from the views contained in the graph, which basically means an octree needs to be constructed from the stored views. This octree is valid until the next global optimization.
* Global opt: is the core reason to use graphs of views. 

