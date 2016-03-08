* A breadth-first construction would make the accesses to the leaf_coord array more structured and might reduce cache-misses ? How pro does that sound ?

* Maybe making this a N^3 tree would improve performance ? Larger groups would be pushed down fewer levels of the tree, again splitting the leaf_coord array into fewer blocks.