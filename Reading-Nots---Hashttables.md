# Hashtables

# hashtables - https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-20/resources/Hashtables.html
* Hash = result of some algorithm taking an incoming string and converting it into a value that could be used for securtiy
* buckets = what is contained in each index of the array of the hashtable
* Collisions = what happens when more than one key gets hashed to the same location of the hashtable

# What are they?
* utilize key value pairs
* every Node/Bucket has a key and a value
* a hash is the ability to encode the key that will eventually map to the location where we can find the value

O(1)

* instead of adding an element to the end of an array, a hash map uses a hash functionn to place each item at a precise index location based off its key

* hash function takes a key and returns an integer. The integer determinds where  the key/value pair shoudl be placed in the array

## Structure
## creating a hash
* hashtables are an array. Turn the key into a numberic number value
1) add or multiply all the ASCII values together
2) Multiply it by a large prime number such as 599
3) Divide the result by the total size of the array
4) Insert into the array at that index

## Collisions
* when more than one key hashes to the same index in an array
* start all buckets as linked lists - if two keys resolve to the same index then their key/value pairs can be stored as a node in a linked list
* must store entire key value pair in the buckets since more than one key can be in the bucket

* to store a value;
1) accept a key
2) caluculate the hash of the key
3) use modulus to convert the hash into an array index
4) store the key with the value by appending both to the end fo a linked list

## internal methods
* Add() 
1) send the key to the GetHash method
2) Once you determine the index of where it hsould be placed, go to that index
3) check if something exists at that index already - if it doesnt, add it with key value pair
4) If something does exist, add the new key/value pair to the data structure within that bucket

* find()
- takes the key, gets the hash and does to the index location. 
- it must then iterate through the bucket to see if hte key exists and return the value

* contains()
- accept the key and return a boolon if that key exists inside the hashtable.
- have the contains call the GetHash and check the hashtable if the key exists in the table given the index returned

* getHash() 
- accept a key as a string, conduct the hash and then return the index of the array where the key/value should be placed

# what is a hashtable
https://www.youtube.com/watch?v=MfhjkfocRR0

# basics of hash tables
https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/

# hash table wiki
https://en.wikipedia.org/wiki/Hash_table