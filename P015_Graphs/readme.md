Input 1:
graph = {0: [1,2], 1: [2], 2: [0,3], 3: [3]}
start = 2
Output: [2, 0, 1, 3]

Input 2:
graph = {2:[]}
start = 2
Output: [2]

Input 3:
graph = {}
start = 2
Output: []

Input 4:
graph = {3: [3]}
start = 3
Output: [3]

Input 5:
graph = {0: [1], 1: [0], 2: [3], 3: [2]}
start = 2
Output: [2,3]

For implementing the DFS for the undirected graph I have two approaches : 1] Using recursion and 2] Using a stack 
Approach 1: Using Recursion
a]In this approach, I will use a recursive function to perform the DFS traversal. The function will take the current node as an argument and will return a list of nodes in the order they were visited. 
b]I have adjecency list i.e graph represented as a dictionary where each key is a node and its corresponding value is a list of its adjacent nodes. 
c]I have maintained the visited dictionary to keep track of the nodes that have been visited.
d]I have defined the helper function that takes the current node,the graph,the visited dictionary,and a list to store the result.
e]It marks the current node as visited and adds it to the result list, then loops over the adjacent nodes of the current node and recursively calls the helper function for each adjacent node if it has not been visited yet.
f]I created the main function that takes the graph and the start node as arguments,initializes the visited dictionary and an empty result list,and calls the helper function with the start node.
g]The main function returns the result list which contains the nodes in the order they were visited.

Edge cases consideration:
a] I have added the condition to check if the graph is empty or the start node is not in the graph. If so, it returns an empty list.
b] Instead of using a list or boolean array,I have used a visited dictionary to track visited nodes as it helps to avoid IndexError in edge cases, especially when node labels are non-sequential integers.
c]Dictionaries are dynamic and can handle any number of nodes, so there is no need to specify the maximum number of nodes.

Approach 2: Using a Stack
a]In this approach, I will use a stack to perform the DFS traversal. The stack follows the Last-In-First-Out (LIFO) principle, which means the last node added to the stack will be the first one to be removed.
b]I have maintained the visited dictionary to keep track of the nodes that have been visited, here I have used dictionary to keep track of visited nodes as it helps to avoid IndexError in edge cases, especially when node labels are non-sequential integers.
c]First,I checked if the starting node is even present in the graph.If it’s not there,then the function will return an empty list immediately since there's nothing to traverse.
d]I added the start node to the stack and also marked it as visited in the dictionary.I also created the result list which will store the nodes in the order they were visited.
e]Then I entered a loop that continues until the stack is not empty.In each iteration,I popped the top node from the stack, added it to the result list,and then added all its unvisited adjacent nodes to the stack. 
f]I reversed the neighbour list before the loop because DFS is supposed to go deeper in a particular direction,and reversing ensures that the lowest index node is popped first as this makes the traversal consistent with recursive DFS.
g]Finally,I returned the result list which contains the nodes in the order they were visited.


Time Complexity: O(N) + O(E)
Space Complexity: O(3N) = O(N)

