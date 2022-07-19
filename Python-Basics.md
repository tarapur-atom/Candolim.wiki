# Dictionaries
* In: d = {'key1':'item1','key2':'item2'}
* In: d 
* Out: {'key1': 'item1', 'key2': 'item2'}
* In: d['key1']
* Out: 'item1'

# Range() function
* In: range(10)
* Out: range(0, 10)
* In: for x in range(10):
*       print(x)
* Out: 0
1
2
3
4
5
6
7
8
9 

# map() function
* Consider above function for square of a number 'x'. Now if we want to run this function through a sequence, we need a for loop. This can be shortened with a map function as follows: 
* format - map(function_name,sequence_name), eg. map(square,sequence)