* [Intro to Hash Tables](https://codefellows.github.io/seattle-javascript-401n14/curriculum/data-structures-and-algorithms/cc-26/resources/Hashtables.html)
* [Watch what is a hash table?](https://youtu.be/MfhjkfocRR0)
* [Read basics of hash tables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/) 
* [Skim hash table wiki](https://en.wikipedia.org/wiki/Hash_table) 

# Hashtables
Hashtables are a data structure that utilize key value pairs. This means every Node or Bucket has both a key, and a value.

The basic idea of a hashtable is the ability to store the key into this data structure, and quickly retrieve the value. This is done through what we call a hash. A hash is the ability to encode the key that will eventually map to a specific location in the data structure that we can look at directly to retrieve the value.

Since we are able to hash our key and determine the exact location where our value is stored, we can do a lookup in an O(1) time complexity. This is ideal when quick lookups are required.

### Hashing
Basically, a hash code turns a key into an integer. It’s very important that hash codes are deterministic: their output is determined only by their input. Hash codes should never have randomness to them. The same key should always produce the same hash code.

### Creating a Hash
A hashtable traditionally is created from an array. I always like the size 1024. this is important for index placement. After you have created your array of the appropriate size, do some sort of logic to turn that “key” into a numeric number value. 

Here is a possible suggestion:

1. Add or multiply all the ASCII values together.
2. Multiply it by a prime number such as 599.
3. Use modulo to get the remainder of the result, when divided by the total size of the array.
4. Insert into the array at that index.

** To achieve a good hashing mechanism**, It is important to have a good hash function with the following basic requirements:

* Easy to compute: It should be easy to compute and must not become an algorithm in itself.
* Uniform distribution: It should provide a uniform distribution across the hash table and should not result in clustering.
* Less collisions: Collisions occur when pairs of elements are mapped to the same hash value. These should be avoided.

