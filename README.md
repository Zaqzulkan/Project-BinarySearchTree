# Binary Search Tree

Balanced binary search tree in JavaScript, from [The Odin Project](https://www.theodinproject.com/). It can insert, delete, traverse (level order, in order, pre order, post order), get the height and depth, check if it's balanced and rebalance.

`node bst.js` builds a tree from 1 to 10, then inserts 80:

```
|               +-- 80
|           +-- 10
|       +-- 9
|   +-- 8
|   |   |   +-- 7
|   |   +-- 6
+-- 5
    |       +-- 4
    |   +-- 3
    +-- 2
        +-- 1
```

`search()` doesn't work yet, it always returns null because I compared the value with the node and not with `node.data`.
