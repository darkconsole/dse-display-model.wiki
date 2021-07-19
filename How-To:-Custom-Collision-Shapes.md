* Copy a BHK collision tree from a working mesh into the final mesh you want to have collision into your final model.
	- the `BSXFlags`
	- the `bhkCollisionObject`
	- Spells > Sanitize > Reorder Blocks

* Make extremely low poly basic shape in Max.

	* Export as Oldrim nif overwrite, `shape.nif` in `ChunkMerge\nifs`

* ChunkMerge:
	- nif-file: overwrite `nifs\output.nif`
	- collision-file `shape.nif`
	- template `template-clutter.nif` (you have to choose the folder, then set the file in the dropdown)
	- tick `mesh data`
	- copy the `bhkMoppBvTreeShape` into the `bhkCollisionObject->bhkRigidBody` on your final model.
	- delete old collision shape that may have been unseated by copying in new shape.
	- make sure the chunk material's material is whatever it should be, and that layer is clutter.

* Run the reorder nodes command in nifskope on final nif.
