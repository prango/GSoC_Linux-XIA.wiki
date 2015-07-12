#Family of perfect hash Functions	

For Understanding family of hash functions we must first understand Hash functions.Let us denote the hash table by V . A hash function maps the elements of the universe to the hash table, h : U → V . Let the size of the hash table be m. We would like the size of the hash table, m to be linear in the size of the set S. 


One family of hash functions that distributes the set S well is the family of Totally random functions, i.e. each element in U is mapped to any one bucket of the hash table with equal probability. The probability that key x is in bucket i is 1/m. There are mN such mappings. 

And second one could be a family of Universal hashing Functions 
Here is list of family of hash functions	
1. Multiplicative family of hash functions  
2. Totally random Functions   
3. Universal hashing Functions    

Open source implementation of hashing families.  
1. [CityHash](https://code.google.com/p/cityhash/) is a family of non-cryptographic hash functions, designed for fast hashing of strings. It has 32-, 64-, 128-, and 256-bit variants.  
2. [FarmHash](https://code.google.com/p/farmhash/) 