Input 1:
nums = [1,2,3,1]
Output : True

Input 2:
nums = [1,2,3,4]
Output : False

Input 3:
nums = []
Output : False

Input 4:
nums = [1]
Output : False 

For implementing the above problem we have 3 approaches : 1] Using 2 loops (brute force) 2] Using the Counter class from the collections module 3] Using the hashing with a set data structure. 

Approach 1:
a] initialize the first loop to traverse the entire array.
b] For each element in the array, initialize the second loop to traverse the entire array.
c] If the element is found in the second loop, then return True.
d] If the element is not found in the second loop, then return False.

Dry run:
nums = [1,2,3,1]
i=0 nums[i] = 1
for j from i=1 to i=n
for nums[1] = 2
nums[0] != nums[1]
for nums[2] = 3
nums[0] != nums[2]
for nums[3] = 1
nums[0] == nums[3] so return True , the loop breaks.

Time complexity: O(n^2) where n is the number of elements in the array.
Space complexity: O(1) as we are not using any extra space.

Approach 2:
a] Initializing the Counter class from the collections module.
b] Using the Counter class to count the frequency of each element in the array. 
c] If the frequency of any element is greater than 1, then return True.
d] If the frequency of any element is not greater than 1, then return False.

Dry run:
nums = [1,2,3,1]
Counter(nums) = {1:2, 2:1, 3:1}
here the frequency of 1 is 2 which is greater than 1 so return True.
Time complexity: O(n) where n is the number of elements in the array.
Space complexity: O(n) as we are using the Counter class which stores the frequency of each element

Approach 3:
a] Initializing an empty set.
b] Traversing the array and adding each element to the set.
c] while traversing the array , if the element is already present in the set, then return True.
d] If no element is repeated, then return False.
e] Using a set is more efficient than Counter when we just want to check for duplicates,because with a set,we don’t need to go through the entire list,as soon as we find a duplicate,we can return True.
f]In the best case,the time complexity can be less than O(n) if the first duplicate is found early.
g]But with Counter,it always builds the complete frequency map,even if we already know a duplicate exists.So it always takes O(n) time and space in all cases,even the best case.

Dry run:
nums = [1,2,3,1]
hash_set = set()
for nums[0] = 1
adding 1 to the set i.e. hash_set = {1}
for nums[1] = 2
adding 2 to the set i.e. hash_set = {1,2}
for nums[2] = 3
adding 3 to the set i.e. hash_set = {1,2,3}
for nums[3] = 1
now here 1 is already present in the set so return True.
Time complexity: O(n) where n is the number of elements in the array, in best case it can be less than O(n) if the first duplicate is found early.
Space complexity: O(n) as we are using a set to store unique elements.



