Merge Two Sorted Lists

📌 Problem

Given the heads of two sorted linked lists, merge them into one sorted linked list.

The new list should be made by combining the nodes of the two lists.

💡 Example

Input:
list1 = [1,2,4]
list2 = [1,3,4]

Output:
[1,1,2,3,4,4]

💻 Language

Java

📂 File

"MergeTwoSortedLists.java"

🧠 Approach

1. Create a dummy node.
2. Compare the values of both linked lists.
3. Add the smaller value to the result list.
4. Move to the next node.
5. Continue until one list becomes empty.
6. Add the remaining nodes to the result.
7. Return the merged list.

⏱️ Complexity

- Time Complexity: O(n + m)
- Space Complexity: O(1)

🎯 Goal

To practice Linked Lists and improve problem-solving skills using Java.

👨‍💻 Author

K.Leela Sri# Merge-Two-Sorted-Lists