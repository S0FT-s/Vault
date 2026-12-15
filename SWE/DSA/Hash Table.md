"Fast and efficient, maps keys into values "

# How it works
Hash tables uses the [[Hashing Concepts]], where each key is translated into a by a hash function into a distinct index in a array.
**It maps the key into values** .
![[Pasted image 20261211082836.png]]

# What is the load factor
The load factor is given by :
$LoadFactor = elements/TableSize$
The lower the load factor the lower the change of [[Hashing Concepts#Collisions|collisions]]

## Rehashing
Rehashing the table is the process of increasing the size of the table and redistributing
every value to new buckets based on their new hash values.

This operation takes time but is necessary to maintaining the high performance of the table
In case of not doing it the hash table can become very slow and not worth the implementation 