Input 1:
nums = [10,9,2,5,3,7,101,18]
Output : 4

Input 2:
nums =  [42,34,35,33,25,4,36]
Output : 3

Input 3:
nums = [9,10,21,22,33,41,50,60]
Output : 8

Input 4:
nums = [0,8,4,12,2,10,6,14,1,9,5,13,3,11,7,15]
Output : 6

Input 5:
nums = []
Output : 0

Input 6:
nums = [1]
Output : 1

For Implementing this problem I came with the following solutions:1] Using the Monotonic Stack (Increasing) 2] Using the Binary Search (Optimal approach) 3] Dynamic Programming (Better approach)
Approach 1: Using the Monotonic Stack (Increasing) [Failed Attempt]
a] My first instinct was to try a monotonic increasing stack, where I would keep only increasing elements and discard anything smaller than the current top.
dry run on Input 1:
nums = [10,9,2,5,3,7,101,18]
max_len=1
stack = [10]
for i from 1 to 8:
i = 1
nums[i] = 9
since stack is not empty and 9 is smaller than 10, pop 10 from stack
append 9 to the stack
update the max_len, max_len = max(1,len(stack)) i.e max(1,1) = 1

i = 2
nums[i] = 2
since stack is not empty and 2 is smaller than 9, pop 9 from stack
append 2 to the stack
update the max_len, max_len = max(1,len(stack)) i.e max(1,1) = 1

i = 3
nums[i] = 5
since stack is not empty and 5 is not smaller than 2, do nothing
append 5 to the stack
update the max_len,max_len = max(1,2) = 2

i = 4
nums[i] = 3
since stack is not empty and 3 smaller than 5, pop 5 from the stack
since stack is not empty and 3 is not smaller than 2, do nothing
append 3 to the stack
update the max_len,max_len = max(2,2) = 2

i = 5
nums[i] = 7
since stack is not empty and 7 is not smaller than 3, do nothing
append 7 to the stack
update the max_len,max_len = max(2,3) = 3

i = 6
nums[i] = 101
since stack is not empty and 101 is not smaller than 7, do nothing
append 101 to the stack
update the max_len,max_len = max(3,4) = 4

i = 7
nums[i] = 18
since stack is not empty and 18 is smaller than 101, pop 101 from the stack
since stack is not empty and 18 is not smaller than 7, do nothing
append 18 to the stack
update the max_len,max_len = max(4,4) = 4

The array is completed the final length that will be returned is 4.

b] but for the Input 2 , nums = [42,34,35,33,25,4,36],this logic fails 
dry run:
stack -> [47] -> 42<47 -> pop 47 from stack
stack -> [42] -> 34<42 -> pop 42 from stack
stack -> [34] -> 35>34 -> push -> [34,35]
stack -> [34,35] -> 33<35 -> pop 35 from stack -> [34] -> 33<34 -> pop 34 from stack -> now stack -> [33] which is not true
The logic fails because it only checks if the current number is smaller than the top of the stack,this approach loses the track of [34,35] as it only compares the current number with the top of the stack instead of the overall best subsequences.

2] Approach 2:Using the Binary Search
a] Now here I thought of storing every sequence in the seperate array and then finding the maximum length of the subsequence using binary search but this approach is not efficient as it will consume a lot of space.
b] Here we need to focus on the length of the subsequence rather than focusing on the subsequences themselves,I used a temporary array to help keep track of the smallest possible ending elements for increasing subsequences of different lengths. For each number in the input array, I used binary search to either find a spot to replace in the temporary array or to extend it if the number is larger than all current elements.In this way I updated
the temporary array inplace and by the end its length is the maximum length of the subsequence.

dry run for the Input 2:
nums = [42,34,35,33,25,4,36]
temp = []
i = 0, nums[0] = 42
key = len(temp) = 0
here l = 0, r = len(temp) - 1 i.e -1
since r < l the while loop breaks
42 is appended to the temp array
temp = [42], len(temp) = 1

i = 1, nums[1] = 34
key = len(temp) = 1
l = 0, r = len(temp) - 1 i.e 0
since r >= l the while loop runs
mid = 0+0/2 = 0
since temp[0] = 42 > 34
key = mid
r = mid - 1 = -1
now r < l  so the while loop breaks
temp[mid] = temp[0] = arr[i] = arr[1] = 34
temp = [34] , len(temp) = 1

i = 2, nums[2] = 35
key = len(temp) = 1
l = 0, r = len(temp) - 1 i.e 0
since r >= l the while loop runs
mid = 0+0/2 = 0
since temp[0] = 34 < 35
l = mid + 1
now here l > r so the while loop breaks
if key = len(temp) = 1
then temp = [34,35] , len(temp) = 2

i = 3, nums[3] = 33
key = len(temp) = 2
l = 0, r = len(temp) - 1 i.e 1
since r >= l the while loop runs
mid = 0+1/2 = 0
since temp[0] = 34 > 33
key = mid
r = mid - 1 = -1
now r < l  so the while loop breaks
temp[mid] = temp[0] = arr[i] = arr[3] = 33
temp = [33,35] , len(temp) = 2

i = 4, nums[4] = 25
key = len(temp) = 2
l = 0, r = len(temp) - 1 i.e 1
since r >= l the while loop runs
mid = 0+1/2 = 0
since temp[0] = 33 > 25
key = mid
r = mid - 1 = -1
now r < l  so the while loop breaks
temp[mid] = temp[0] = arr[i] = arr[4] = 25
temp = [25,35], len(temp) = 2

i = 5, nums[5] = 4
key = len(temp) = 2
l = 0, r = len(temp) - 1 i.e 1
since r >= l the while loop runs
mid = 0+1/2 = 0
since temp[0] = 25 > 4
key = mid
r = mid - 1 = -1
now r < l  so the while loop breaks
temp[mid] = temp[0] = arr[i] = arr[5] = 4
temp = [4,35], len(temp) = 2

i = 6, nums[6] = 36
key = len(temp) = 2
l = 0, r = len(temp) - 1 i.e 1
since r >= l the while loop runs
mid = 0+1/2 = 0
since temp[0] = 4 < 36
l = mid + 1 = 1
l = r = 1
mid = 1 + 1/2 = 2/2 = 1
since temp[1] = 35 < 36 
l = mid + 1 = 2
now l > r so the while loop breaks
key = len(temp) = 2
then temp = [4,35,36], len(temp) = 3

The iteration stops here as we completed the array, the length of the temp array will be returned as final answer.

Time Complexity : O(nlogn)
Space Complexity : O(n) 


3] Approach 3: Using Dynamic Programming Approach (Bottom - Up)
a] I thought of each index as a possible starting point of a subsequence.
b] At every index, I tried  exploring all the elements to its right and check if any of them can extend the current subsequence. This naturally gives a tree of decisions where each node explores all valid increasing paths going forward.
c] But doing this resulted in recalculating the same subproblems multiple times,like exploring the same increasing path again and again from different branches.
d]So,to avoid this,I used lrucache to store the results of each index,which saved previously computed answers and returned them in O(1) time if encountered again.

Dry Run:
nums = [1,2,4,3]

dfs(3):
Index 3: nums[3] = 3
No j > 3, so nothing to compare.
Return 1
dfs(3) = 1

dfs(2):
Index 2: nums[2] = 4
j = 3: nums[3] = 3 ,its not greater than 4 so skip
Return 1
dfs(2) = 1

dfs(1):
Index 1: nums[1] = 2
j = 2: nums[2] = 4,as 4>2,recurse:
dfs(2) = 1 So 1 + dfs(2) = 2
j = 3: nums[3] = 3,as 3>2,recurse:
dfs(3) = 1 So 1 + dfs(3) = 2
max_len = max(2, 2) = 2
dfs(1) = 2

dfs(0):
Index 0: nums[0] = 1
j = 1: nums[1] = 2,as 2>1,recurse:
dfs(1) = 2 → 1 + dfs(1) = 3
j = 2: nums[2] = 4,as 4>1,recurse:
dfs(2) = 1 → 1 + dfs(2) = 2
j = 3: nums[3] = 3,as 3>1,recurse:
dfs(3) = 1 → 1 + dfs(3) = 2
max_len = max(3, 2, 2) = 3
dfs(0) = 3

now in the cache we will be having the results as:
{0:3,1:2,2:1,3:1}

max(dfs(i) for i in range(4)) = max(3,2,1,1) = 3

so the Longest Increasing Subsequence length will be 3.

Time Complexity : O(n^2)
Space Complexity : O(n) for the cache
