# Binary Search Tree

A balanced binary search tree in JavaScript, built from a sorted array. It also draws itself in the terminal, which is the best part.

## What it can do

- Build a balanced tree, insert, and delete (yes, also the annoying case with two children)
- Level order, in order, pre order and post order traversal with a callback
- Height, depth, a balance check and a rebalance

## Run it

```bash
node bst.js
```

It builds a tree from 1 to 10, adds 80 and prints the result. ```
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

The 80 hangs far out on the right, like that one friend in every group photo.

## Known issues

`search()` compares the value with the root node itself instead of its data, so it returns `null` before it starts looking. The array should be sorted and free of duplicates before you hand it over.

## What I practiced

- Recursion, and then more recursion
- The three ways to delete a node
- When a tree is balanced and why it matters

Part of [The Odin Project](https://www.theodinproject.com/).
