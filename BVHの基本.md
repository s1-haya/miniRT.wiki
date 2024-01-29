## BVH（Bounding Volume Hierarchy）とは
幾何学的オブジェクトの集合上の木構造。幾何学的オブジェクトは葉ノード。領域を分割して探索する葉ノードを探索する。Bounding volumeはAABBを適用する

>Bounding Volume
境界領域の中に含まれるオブジェクトの和集合

> A bounding volume hierarchy (BVH) is a [tree structure](https://en.wikipedia.org/wiki/Tree_structure) on a set of [geometric](https://en.wikipedia.org/wiki/Geometric) objects. All geometric objects, which form the leaf nodes of the tree, are wrapped in [bounding volumes](https://en.wikipedia.org/wiki/Bounding_volume). by wiki

## Why BVH?
- reduce memory usage, 
- restrict further search space and thus reduce traversal time.

reason:  to eliminate potential intersection candidates within a scene by omitting geometric objects located in bounding volumes which are not intersected by the current ray

## 構築

### 構造
-　完全二分木
- 葉ノードが幾何学的オブジェクト
- 各ノードがAABBを持つ

### 発展
top_downは実装しやすいが、ベストプラクティスではない
bottom_upはtop_downと逆
さらにパフォーマンスを上げるためにワイドツリーや表面領域ヒューリスティック、並列処理などがある。

> AABBs are much simpler to test for intersection than OBBs, but have the disadvantage that when the model is rotated they cannot be simply rotated with it, but need to be recomputed.



> - The nodes contained in any given sub-tree should be near each other. The lower down the tree, the nearer the nodes should be to each other. 
> - Each node in the BVH should be of minimum volume.
> - The sum of all bounding volumes should be minimal.
> - Greater attention should be paid to nodes near the root of the BVH. Pruning a node near the root of the tree removes more objects from further consideration.
> - The volume of overlap of sibling nodes should be minimal.
> - The BVH should be balanced with respect to both its node structure and its content. Balancing allows as much of the BVH as possible to be pruned whenever a branch is not traversed into.
> Both top-down and bottom-up methods are considered off-line methods as they both require all primitives to be available before construction starts. Insertion methods build the tree by inserting one object at a time, starting from an empty tree. The insertion location should be chosen that causes the tree to grow as little as possible according to a cost metric. Insertion methods are considered on-line methods since they do not require all primitives to be available before construction starts and thus allow updates to be performed at runtime.


## 将来
- combined with [scene graph](https://en.wikipedia.org/wiki/Scene_graph) methods, and [geometry instancing](https://en.wikipedia.org/wiki/Geometry_instancing)