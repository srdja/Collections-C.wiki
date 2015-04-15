### HashTable Guide

##### Creating a new hashtable
A hashtable object can be created by calling the "constructor" function.
```c
HashTable *table = hashtable_new();
```
If a HashTable is created this way, it will by default be configured to work with **string keys**. It can, however be configured to work with other types of keys by passing a `HashTableConf` object to the `hashtable_new_conf()` constructor function.   

##### HashTableConf

For instance if we wanted to construct a HashTable that would work with integer keys, we would first need to
initialize a configuration object:
```c
HashTableConf config;
hashtable_conf_init(&config);
```
After we have initialized our configuration object we need to set three fields in order to use non-string keys
```c
config.hash        = GENERAL_HASH;
config.key_length  = KEY_LENGTH_INT;
config.key_compare = CMP_INT;
```
where `hash` is the hash function, `key_length` is the length of the key in bytes and `key_compare` is the key comparator function. 
  
 - Pointers themselves can also be used as keys by setting `POINTER_HASH` `KEY_LENGTH_POINTER` and `CMP_POINTER`. 
    
Now that we have to config object set, we can pass it to the constructor function
```c
HashTable *table = hashtable_new_conf(&config);
```
##### Adding key-value mappings
```c
bool is_added = hashtable_add(table, "key", "value");
```
##### Removing key-value mappings
```c
void *value = hashtable_remove(table, "key");
```
