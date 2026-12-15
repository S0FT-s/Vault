**"Takes a input and returns a integer"**


```
hash("apple") -> 7 index 7
hash("pear") -> 5 index 5
hash("apple") -> 7 
```

**The same input is going to give the same key** 
**Different inputs should give 2 different keys but sometimes doesn't happens and we have a [[#Collisions]]**
---
# Collisions 



The chance of a collision grows as the number of inputs grows.

### key features and concepts
* **Unavoidable**: Collisions are mathematical guaranteed**
* ***Probability-Based***: The chance of a collision grows  with the inputs*
* **Impact**: Collisions can be a minor inconvenience or catastrophic

## Mitigation's
* **Chaining**: Store multiple values in the same indexg as a linked list.
````
index 0: empty
index 1: [ ("a", 10) -> ("b", 20) ]
index 2: empty
index 3: ...
````
Note: 
The key is also store to compare, if the bucket only hold like 0 or 1 entries the operations stay close to O(1)
If the bucket have many collision we can lose efficiency and have the map behave like a link list with O(n) 

* **Open addressing**: If the index is occupied look for another spot in front until find
Example:
```
insert "a" → slot 1 (free)
insert "b" → slot 1 taken, slot 2 free → stored at 2

lookup "b" → start at slot 1, it holds "a", not a match
           → next slot 2, it holds "b", found
```

### But what is the best method
 There is no perfect method 
 
 **Chaining is often the better default when:**
- You need deletions to be simple and frequent.
- Values are large, or entries are expensive to move, since chaining never shifts other entries.
- You want to tolerate a fuller table without performance falling off sharply.
- You're writing a general-purpose structure and want predictable behavior with a rough worst case.
**Open addressing is often better when:**
- Memory matters and you want to avoid per-entry pointers and allocations.
- Keys and values are small, and the table fits well in cache, so scanning a contiguous array is fast.
- You can keep the load factor low (for example, under about 0.5 to 0.7) and resize as needed.