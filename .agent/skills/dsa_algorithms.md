---
name: dsa_algorithms
description: |
  Cấu trúc dữ liệu và giải thuật đầy đủ với Java.
  Covers: Big-O analysis, 10 core data structures, sorting/searching,
  15 algorithm techniques (DP/Greedy/Divide&Conquer/Two Pointers/Sliding Window...),
  Java Collections complexity, real-world optimization patterns.
  Sources: bigocheatsheet.com, GeeksforGeeks, Baeldung, CLRS
---

# Data Structures & Algorithms (DSA)

> Source: bigocheatsheet.com + GeeksforGeeks + Baeldung + CLRS  
> Language: Java 21

---

## PART 1: COMPLEXITY ANALYSIS (Big-O)

### 1.1 Big-O Notation

```
Big-O = Upper bound (Worst Case) complexity

Order of growth (best → worst):
  O(1)        → Constant      ← EXCELLENT
  O(log n)    → Logarithmic   ← GOOD
  O(n)        → Linear        ← FAIR
  O(n log n)  → Linearithmic  ← FAIR
  O(n²)       → Quadratic     ← BAD
  O(n³)       → Cubic         ← HORRIBLE
  O(2ⁿ)       → Exponential   ← HORRIBLE
  O(n!)       → Factorial     ← HORRIBLE

Three notations:
  Ω (Omega) = Best case
  Θ (Theta) = Average case
  O (Big-O) = Worst case (most used in interviews)
```

### 1.2 Complexity Rules

```java
// Rule 1: Drop constants
// O(2n) → O(n)
for (int i = 0; i < n; i++) doA();   // O(n)
for (int i = 0; i < n; i++) doB();   // O(n)
// Total: O(2n) → O(n)

// Rule 2: Drop non-dominant terms
// O(n² + n) → O(n²)

// Rule 3: Sequential = ADD
doA(n); // O(n)
doB(n); // O(n²)
// Total: O(n + n²) → O(n²)

// Rule 4: Nested loops = MULTIPLY
for (int i = 0; i < n; i++)      // O(n)
    for (int j = 0; j < n; j++)  // O(n)
         doWork();                 // → O(n²)

// Rule 5: Divide-based (log n)
// Algorithm that halves input each step = O(log n)
// Binary search, balanced BST ops

// Quick identification:
void linear(int[] arr) {
    for (int x : arr) process(x);          // O(n)
}
void quadratic(int[] arr) {
    for (int i = 0; i < arr.length; i++)   // O(n²)
        for (int j = 0; j < arr.length; j++)
            process(arr[i], arr[j]);
}
void logarithmic(int[] arr, int target) {  // O(log n)
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;     // halves each time
        if (arr[mid] == target) return;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
}
```

### 1.3 Space Complexity

```java
// O(1) - Constant space (no extra data structure)
int sum = 0;
for (int x : arr) sum += x;        // only 1 variable

// O(n) - Linear space (extra array/list proportional to input)
int[] copy = Arrays.copyOf(arr, arr.length); // same size as input
List<Integer> list = new ArrayList<>(arr.length);

// O(log n) - Recursive call stack (depth = log n for balanced recursion)
int binarySearch(int[] arr, int lo, int hi, int target) {
    // stack depth = O(log n)
}

// O(n) - Recursive call stack (linear depth)
int factorial(int n) {
    return n == 0 ? 1 : n * factorial(n - 1); // O(n) stack depth
}
```

---

## PART 2: DATA STRUCTURES

### 2.1 Big-O Reference Table

```
Data Structure      │ Access   │ Search   │ Insert   │ Delete   │ Space
────────────────────┼──────────┼──────────┼──────────┼──────────┼───────
Array               │ O(1)     │ O(n)     │ O(n)     │ O(n)     │ O(n)
Dynamic Array       │ O(1)     │ O(n)     │ O(1)*    │ O(n)     │ O(n)
Stack               │ O(n)     │ O(n)     │ O(1)     │ O(1)     │ O(n)
Queue               │ O(n)     │ O(n)     │ O(1)     │ O(1)     │ O(n)
Singly Linked List  │ O(n)     │ O(n)     │ O(1)     │ O(1)     │ O(n)
Doubly Linked List  │ O(n)     │ O(n)     │ O(1)     │ O(1)     │ O(n)
Hash Table          │ N/A      │ O(1)     │ O(1)     │ O(1)     │ O(n)
Binary Search Tree  │ O(log n) │ O(log n) │ O(log n) │ O(log n) │ O(n)
AVL Tree            │ O(log n) │ O(log n) │ O(log n) │ O(log n) │ O(n)
Red-Black Tree      │ O(log n) │ O(log n) │ O(log n) │ O(log n) │ O(n)
Heap (Binary)       │ O(1)**   │ O(n)     │ O(log n) │ O(log n) │ O(n)
Graph (Adj List)    │ O(1)     │ O(V+E)   │ O(1)     │ O(E)     │ O(V+E)
Trie                │ O(m)     │ O(m)     │ O(m)     │ O(m)     │ O(n*m)

* amortized
** peek only (min/max)
m = key length, V = vertices, E = edges
```

### 2.2 Arrays & Dynamic Arrays

```java
// Array: fixed-size, O(1) access, O(n) insert/delete
int[] arr = new int[10];
arr[0] = 42;                     // O(1) - direct access by index

// Dynamic Array (ArrayList):
List<Integer> list = new ArrayList<>();
list.add(42);                    // O(1) amortized - resize doubles capacity
list.get(0);                     // O(1)
list.remove(0);                  // O(n) - shift all elements

// When to use:
// ✓ Need random access (index-based)
// ✓ Know size upfront
// ✓ Mostly reads, few inserts at end
// ✗ Frequent insert/delete at middle → use LinkedList/Deque

// Common array tricks:
// Prefix sum - precompute cumulative sums for range queries
int[] prefix = new int[arr.length + 1];
for (int i = 0; i < arr.length; i++) {
    prefix[i + 1] = prefix[i] + arr[i];
}
// Query sum from index l to r: prefix[r+1] - prefix[l]  → O(1) after O(n) build

// 2D array:
int[][] matrix = new int[rows][cols];
int value = matrix[row][col]; // O(1)
```

### 2.3 Linked List

```java
public class Node<T> {
    T data;
    Node<T> next;
    Node(T data) { this.data = data; }
}

public class LinkedList<T> {
    private Node<T> head;

    // Insert at head: O(1)
    public void prepend(T value) {
        Node<T> newNode = new Node<>(value);
        newNode.next = head;
        head = newNode;
    }

    // Insert at tail: O(n) without tail pointer, O(1) with
    // Delete by value: O(n) search + O(1) delete
    // Search: O(n)

    // Detect cycle: Floyd's Algorithm (Two Pointers!)
    public boolean hasCycle() {
        Node<T> slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;           // moves 1 step
            fast = fast.next.next;      // moves 2 steps
            if (slow == fast) return true; // they meet → cycle!
        }
        return false;
    }

    // Reverse linked list: O(n)
    public Node<T> reverse(Node<T> node) {
        Node<T> prev = null, curr = node;
        while (curr != null) {
            Node<T> next = curr.next;
            curr.next = prev;    // reverse pointer
            prev = curr;
            curr = next;
        }
        return prev; // new head
    }

    // Find middle node (Floyd's Tortoise):
    public Node<T> findMiddle() {
        Node<T> slow = head, fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow; // slow is at middle
    }
}

// Java LinkedList: use ArrayDeque instead for Stack/Queue!
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2);
stack.pop(); // O(1)
```

### 2.4 Stack & Queue

```java
// Stack (LIFO): push/pop/peek all O(1)
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);     // add to top
stack.pop();       // remove from top
stack.peek();      // view top without removing

// Queue (FIFO): offer/poll/peek all O(1)
Queue<Integer> queue = new LinkedList<>();
// Or better: ArrayDeque
Queue<Integer> queue2 = new ArrayDeque<>();
queue2.offer(1);   // add to back
queue2.poll();     // remove from front
queue2.peek();     // view front

// Priority Queue (Min-Heap by default): O(log n) insert/remove
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
minHeap.offer(3); minHeap.offer(1); minHeap.offer(2);
minHeap.poll(); // returns 1 (minimum)

// Custom PQ:
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]); // sort by first element

// Deque (Double-ended queue):
Deque<Integer> deque = new ArrayDeque<>();
deque.offerFirst(1);    // add to front
deque.offerLast(2);     // add to back
deque.pollFirst();      // remove from front
deque.pollLast();       // remove from back

// Use cases:
// Stack → Balanced parentheses, undo/redo, DFS
// Queue → BFS, task scheduling
// PriorityQueue → Dijkstra, top-K problems, A*
// Deque → Sliding window maximum, monotonic deque
```

### 2.5 Hash Table (HashMap/HashSet)

```java
// HashMap internals:
// array of linked lists (Java 8+: converts to TreeMap when bucket has 8+ entries)
// hashCode() → index → equals() check → key/value

// O(1) average for all ops; O(n) worst case (all same hash = collision)

Map<String, Integer> map = new HashMap<>();
map.put("key", 1);                    // O(1)
map.get("key");                       // O(1)
map.containsKey("key");               // O(1)
map.getOrDefault("key", 0);          // O(1)
map.merge("key", 1, Integer::sum);    // O(1) - increment or initialize
map.computeIfAbsent("key", k -> new ArrayList<>()).add("value"); // O(1)

// Frequency count (very common pattern):
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) {
    freq.merge(c, 1, Integer::sum);   // count char frequency
}
// Or: freq.put(c, freq.getOrDefault(c, 0) + 1);

// Group by (groupingBy pattern):
Map<Integer, List<String>> byLength = new HashMap<>();
for (String word : words) {
    byLength.computeIfAbsent(word.length(), k -> new ArrayList<>()).add(word);
}
// Or: words.stream().collect(Collectors.groupingBy(String::length))

// HashSet: unique collection, O(1) contains
Set<Integer> seen = new HashSet<>();
if (seen.contains(num)) return true; // already seen
seen.add(num);

// LinkedHashMap: maintains insertion order
// TreeMap: sorted by key, O(log n) ops
TreeMap<Integer, String> sorted = new TreeMap<>();
sorted.firstKey();    // minimum key
sorted.lastKey();     // maximum key
sorted.floorKey(5);   // largest key ≤ 5
sorted.ceilingKey(5); // smallest key ≥ 5
```

### 2.6 Trees

```java
// Binary Tree node:
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

// Tree Traversals (all O(n)):
// Inorder: left → root → right (gives sorted order for BST!)
void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    process(root.val);      // ← process here
    inorder(root.right);
}

// Preorder: root → left → right (copy tree, serialize)
void preorder(TreeNode root) {
    if (root == null) return;
    process(root.val);      // ← process here (before children)
    preorder(root.left);
    preorder(root.right);
}

// Postorder: left → right → root (delete tree, calculate subtree values)
void postorder(TreeNode root) {
    if (root == null) return;
    postorder(root.left);
    postorder(root.right);
    process(root.val);      // ← process here (after children)
}

// Level-order BFS (level by level):
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int levelSize = queue.size(); // crucial: snapshot level size
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}

// Height of tree:
int height(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(height(root.left), height(root.right));
}

// BST property: left < root < right (enables O(log n) search)
// Java TreeMap/TreeSet ARE balanced BSTs (Red-Black Tree)
```

### 2.7 Heap (Priority Queue)

```java
// Binary Min-Heap: parent ≤ children
// Stored as array: parent at i, children at 2i+1 and 2i+2
// Java: PriorityQueue (min-heap by default)

// Top-K Largest elements using Min-Heap: O(n log k)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
for (int num : nums) {
    minHeap.offer(num);
    if (minHeap.size() > k) minHeap.poll(); // remove smallest
}
// minHeap now contains K largest (top = k-th largest)
int kthLargest = minHeap.peek();

// Merge K sorted lists using Min-Heap:
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
// [value, listIndex, elementIndex]

// K Closest Points to Origin:
PriorityQueue<int[]> pq = new PriorityQueue<>(
    (a, b) -> (a[0]*a[0] + a[1]*a[1]) - (b[0]*b[0] + b[1]*b[1])
);
```

### 2.8 Graph

```java
// Representations:
// 1. Adjacency List (sparse graphs, recommended)
Map<Integer, List<Integer>> adjList = new HashMap<>();
adjList.computeIfAbsent(0, k -> new ArrayList<>()).add(1);
adjList.computeIfAbsent(0, k -> new ArrayList<>()).add(2);

// 2. Adjacency Matrix (dense graphs)
int[][] matrix = new int[n][n];
matrix[0][1] = 1; // edge 0→1

// DFS (Depth-First Search): O(V + E)
Set<Integer> visited = new HashSet<>();
void dfs(int node, Map<Integer, List<Integer>> graph) {
    visited.add(node);
    process(node);
    for (int neighbor : graph.getOrDefault(node, Collections.emptyList())) {
        if (!visited.contains(neighbor)) dfs(neighbor, graph);
    }
}

// BFS (Breadth-First Search): O(V + E) - shortest path in unweighted graph
int[] bfs(int start, int target, Map<Integer, List<Integer>> graph) {
    Queue<Integer> queue = new ArrayDeque<>();
    Set<Integer> visited = new HashSet<>();
    queue.offer(start);
    visited.add(start);
    int[] dist = new int[n]; // distance from start
    while (!queue.isEmpty()) {
        int node = queue.poll();
        for (int neighbor : graph.getOrDefault(node, Collections.emptyList())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                dist[neighbor] = dist[node] + 1;
                queue.offer(neighbor);
            }
        }
    }
    return dist;
}

// Topological Sort (DAG, dependency ordering): O(V + E)
// Kahn's Algorithm (BFS-based):
int[] topologicalSort(int n, int[][] edges) {
    int[] inDegree = new int[n];
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        inDegree[e[1]]++;
    }
    Queue<Integer> queue = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (inDegree[i] == 0) queue.offer(i);
    int[] result = new int[n];
    int idx = 0;
    while (!queue.isEmpty()) {
        int node = queue.poll();
        result[idx++] = node;
        for (int neighbor : adj.get(node)) {
            if (--inDegree[neighbor] == 0) queue.offer(neighbor);
        }
    }
    return result;
}
```

### 2.9 Trie (Prefix Tree)

```java
// O(m) for all ops where m = key length
class TrieNode {
    TrieNode[] children = new TrieNode[26]; // for lowercase letters
    boolean isEnd = false;
}

class Trie {
    private final TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return node.isEnd;
    }

    public boolean startsWith(String prefix) {
        TrieNode node = root;
        for (char c : prefix.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return true;
    }
}
// Use: autocomplete, spell check, IP routing, word dictionaries
```

---

## PART 3: SORTING ALGORITHMS

### 3.1 Complexity Reference

```
Algorithm        │ Best      │ Average    │ Worst      │ Space   │ Stable?
─────────────────┼───────────┼────────────┼────────────┼─────────┼────────
Quicksort        │ O(n log n)│ O(n log n) │ O(n²)      │ O(log n)│ No
Mergesort        │ O(n log n)│ O(n log n) │ O(n log n) │ O(n)    │ Yes
Heapsort         │ O(n log n)│ O(n log n) │ O(n log n) │ O(1)    │ No
Timsort (Java)   │ O(n)      │ O(n log n) │ O(n log n) │ O(n)    │ Yes
Counting Sort    │ O(n+k)    │ O(n+k)     │ O(n+k)     │ O(k)    │ Yes
Bucket Sort      │ O(n+k)    │ O(n)       │ O(n²)      │ O(n+k)  │ Yes
Radix Sort       │ O(nk)     │ O(nk)      │ O(nk)      │ O(n+k)  │ Yes
Bubble Sort      │ O(n)      │ O(n²)      │ O(n²)      │ O(1)    │ Yes
Insertion Sort   │ O(n)      │ O(n²)      │ O(n²)      │ O(1)    │ Yes
Selection Sort   │ O(n²)     │ O(n²)      │ O(n²)      │ O(1)    │ No

Java Arrays.sort():
  - primitives: Dual-Pivot Quicksort O(n log n)
  - objects: Timsort O(n log n) stable
```

### 3.2 Key Sorting Implementations

```java
// Merge Sort: O(n log n), stable, O(n) space
void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;     // avoid integer overflow!
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

void merge(int[] arr, int left, int mid, int right) {
    int[] temp = Arrays.copyOfRange(arr, left, right + 1);
    int i = 0, j = mid - left + 1, k = left;
    while (i <= mid - left && j <= right - left) {
        if (temp[i] <= temp[j]) arr[k++] = temp[i++];
        else                     arr[k++] = temp[j++];
    }
    while (i <= mid - left) arr[k++] = temp[i++];
    while (j <= right - left) arr[k++] = temp[j++];
}

// Quick Sort: O(n log n) avg, O(n²) worst, O(1) space
void quickSort(int[] arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

int partition(int[] arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            int tmp = arr[i]; arr[i] = arr[j]; arr[j] = tmp;
        }
    }
    int tmp = arr[i+1]; arr[i+1] = arr[high]; arr[high] = tmp;
    return i + 1;
}

// Java built-in (ALWAYS prefer this in production!):
Arrays.sort(arr);                          // for primitives
Arrays.sort(arr, 0, arr.length);          // partial sort
Arrays.sort(arr, Comparator.reverseOrder()); // for Integer[]
Collections.sort(list);                   // for List
list.sort(Comparator.comparing(Person::getName).thenComparing(Person::getAge));
```

### 3.3 Custom Comparator Patterns

```java
// Sort array of arrays:
int[][] intervals = {{1,3},{2,6},{8,10}};
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);       // sort by start time
Arrays.sort(intervals, (a, b) -> a[1] - b[1]);       // sort by end time

// Sort strings by length, then alphabetically:
String[] words = {"banana", "apple", "fig"};
Arrays.sort(words, Comparator.comparingInt(String::length)
                              .thenComparing(Comparator.naturalOrder()));

// ⚠️ Integer overflow in comparator!
// ❌ wrong: (a, b) -> a - b  (overflow if a is very negative, b is very positive)
// ✅ safe:  Integer.compare(a, b)  or  (a, b) -> a < b ? -1 : a > b ? 1 : 0
```

---

## PART 4: SEARCHING ALGORITHMS

```java
// Linear Search: O(n) — for unsorted data
int linearSearch(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) return i;
    }
    return -1;
}

// Binary Search: O(log n) — REQUIRES SORTED data!!!
int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;  // ← avoid integer overflow!
        if (arr[mid] == target) return mid;
        if (arr[mid] < target)  lo = mid + 1;
        else                    hi = mid - 1;
    }
    return -1;
}

// Binary Search Template (find leftmost / rightmost):
// Leftmost position where arr[mid] >= target:
int lowerBound(int[] arr, int target) {
    int lo = 0, hi = arr.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] < target) lo = mid + 1;
        else                   hi = mid;
    }
    return lo;
}

// Binary Search on answer (when search space is a range):
// "Find minimum X such that condition(X) is true"
int minCapacityToShipPackages(int[] weights, int days) {
    int lo = Arrays.stream(weights).max().getAsInt(); // min possible
    int hi = Arrays.stream(weights).sum();             // max possible
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(weights, days, mid)) hi = mid;    // try smaller
        else                             lo = mid + 1; // need more capacity
    }
    return lo;
}

// Java built-in binary search:
int idx = Arrays.binarySearch(sortedArr, target); // returns index or negative
int idx2 = Collections.binarySearch(sortedList, target);
```

---

## PART 5: ALGORITHM TECHNIQUES / PATTERNS

### 5.1 Two Pointers

```
Use when: array/list problems, pairs, palindromes, sorted arrays
Reduces O(n²) → O(n)
```

```java
// Pattern 1: Opposite ends → move inward
// Two Sum in sorted array:
int[] twoSum(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target) return new int[]{left, right};
        if (sum < target)  left++;   // need larger sum
        else               right--;  // need smaller sum
    }
    return new int[]{-1, -1};
}

// Palindrome check:
boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) return false;
        left++; right--;
    }
    return true;
}

// Pattern 2: Same direction (fast & slow)
// Remove duplicates from sorted array (in-place):
int removeDuplicates(int[] arr) {
    int slow = 0;
    for (int fast = 1; fast < arr.length; fast++) {
        if (arr[fast] != arr[slow]) {
            slow++;
            arr[slow] = arr[fast]; // move unique to front
        }
    }
    return slow + 1; // new length
}

// Container with Most Water:
int maxWater(int[] height) {
    int left = 0, right = height.length - 1, maxArea = 0;
    while (left < right) {
        maxArea = Math.max(maxArea, Math.min(height[left], height[right]) * (right - left));
        if (height[left] < height[right]) left++;
        else                              right--;
    }
    return maxArea;
}
```

### 5.2 Sliding Window

```
Use when: contiguous subarray/substring problems
Reduces O(n²) → O(n)
Two variants: Fixed-size window | Variable-size window
```

```java
// Fixed window: Max sum of k consecutive elements
int maxSumWindow(int[] arr, int k) {
    int windowSum = 0;
    for (int i = 0; i < k; i++) windowSum += arr[i]; // first window
    int maxSum = windowSum;
    for (int i = k; i < arr.length; i++) {
        windowSum += arr[i] - arr[i - k];  // slide: add new, remove old
        maxSum = Math.max(maxSum, windowSum);
    }
    return maxSum;
}

// Variable window: Longest substring without repeating characters
int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> window = new HashMap<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        // Shrink window if duplicate found:
        window.merge(c, 1, Integer::sum);
        while (window.get(c) > 1) {
            char leftChar = s.charAt(left++);
            window.merge(leftChar, -1, Integer::sum);
            if (window.get(leftChar) == 0) window.remove(leftChar);
        }
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}

// Sliding Window Maximum (Monotonic Deque):
int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length;
    int[] result = new int[n - k + 1];
    Deque<Integer> deque = new ArrayDeque<>(); // stores indices
    for (int i = 0; i < n; i++) {
        // Remove elements outside window:
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1)
            deque.pollFirst();
        // Remove elements smaller than current (they'll never be max):
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i])
            deque.pollLast();
        deque.offerLast(i);
        if (i >= k - 1) result[i - k + 1] = nums[deque.peekFirst()];
    }
    return result;
}
```

### 5.3 Binary Search on Answer

```java
// Pattern: monotonic condition → binary search on the answer space
// "What's the minimum/maximum X that satisfies condition Y?"

// Example: Koko eating bananas
int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = Arrays.stream(piles).max().getAsInt();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        // Can Koko eat all bananas in h hours at speed mid?
        long hours = 0;
        for (int pile : piles) hours += (pile + mid - 1) / mid; // ceil division
        if (hours <= h) hi = mid;   // try slower
        else            lo = mid + 1; // need faster
    }
    return lo;
}
```

### 5.4 Dynamic Programming (DP)

```
Use when: overlapping subproblems + optimal substructure
Two approaches:
  1. Top-down (Memoization): recursion + cache
  2. Bottom-up (Tabulation): iterative, build up from base cases
```

```java
// Classic: Fibonacci
// O(2^n) naive:
int fib(int n) { return n <= 1 ? n : fib(n-1) + fib(n-2); }

// O(n) with memoization:
int[] memo = new int[n + 1];
Arrays.fill(memo, -1);
int fib(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
}

// O(n) tabulation (often preferred):
int fib(int n) {
    if (n <= 1) return n;
    int[] dp = new int[n + 1];
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// O(1) space optimization (only need last 2):
int fib(int n) {
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
}

// Longest Common Subsequence (LCS): O(m*n)
int lcs(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[m][n];
}

// 0/1 Knapsack: O(n*W)
int knapsack(int[] weights, int[] values, int W) {
    int n = weights.length;
    int[][] dp = new int[n + 1][W + 1];
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i-1][w]; // don't take item i
            if (weights[i-1] <= w) // take item i (if fits)
                dp[i][w] = Math.max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
        }
    }
    return dp[n][W];
}

// Coin Change (min coins to make amount): O(amount * n)
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1); // infinity
    dp[0] = 0;
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) dp[i] = Math.min(dp[i], dp[i - coin] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}

// DP Framework (think in states):
// 1. Define state: dp[i] = "optimal value considering first i elements"
// 2. Recurrence: how dp[i] relates to dp[i-1], dp[i-2], ...
// 3. Base case: dp[0], dp[1], ...
// 4. Answer: usually dp[n] or max(dp)
```

### 5.5 Greedy

```
Use when: local optimum = global optimum (not always true!)
No backtracking. Make best choice at each step.
```

```java
// Activity Selection: max non-overlapping intervals
int maxMeetings(int[][] intervals) {
    // Sort by END time (greedy choice!)
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
    int count = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] interval : intervals) {
        if (interval[0] >= lastEnd) { // no overlap with last selected
            count++;
            lastEnd = interval[1];
        }
    }
    return count;
}

// Jump Game: can you reach end?
boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;      // can't reach here
        maxReach = Math.max(maxReach, i + nums[i]); // extend reach
    }
    return true;
}

// Minimum platforms (trains scheduling):
// Sort arrivals and departures separately, two-pointer
int minPlatforms(int[] arrival, int[] departure) {
    Arrays.sort(arrival);
    Arrays.sort(departure);
    int platforms = 0, maxPlatforms = 0, i = 0, j = 0;
    while (i < arrival.length) {
        if (arrival[i] <= departure[j]) { platforms++; i++; }
        else                            { platforms--; j++; }
        maxPlatforms = Math.max(maxPlatforms, platforms);
    }
    return maxPlatforms;
}
```

### 5.6 Divide & Conquer

```java
// Template: divide → conquer → combine
T solve(input) {
    if (base case) return base result;
    left  = solve(left half of input);
    right = solve(right half of input);
    return combine(left, right);
}

// Count inversions (Merge Sort variant):
long countInversions(int[] arr, int left, int right) {
    if (left >= right) return 0;
    int mid = left + (right - left) / 2;
    long count = countInversions(arr, left, mid)
               + countInversions(arr, mid + 1, right);
    count += mergeAndCount(arr, left, mid, right);
    return count;
}

// Binary Search IS divide & conquer. Merge Sort IS divide & conquer.
```

### 5.7 Backtracking

```java
// Template: explore → add to result → undo
void backtrack(state, choices) {
    if (goal reached) { result.add(copy of state); return; }
    for each choice in choices:
        if (valid choice):
            make choice;           // add to state
            backtrack(state, reduced choices);
            undo choice;           // backtrack
}

// Generate all subsets: O(2^n)
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(result, new ArrayList<>(), nums, 0);
    return result;
}
void backtrack(List<List<Integer>> result, List<Integer> current, int[] nums, int start) {
    result.add(new ArrayList<>(current)); // all subsets, not just leaves
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);
        backtrack(result, current, nums, i + 1); // i+1 to avoid reuse
        current.remove(current.size() - 1);      // undo (backtrack!)
    }
}

// N-Queens: O(n!)
// Sudoku solver: O(9^81) worst case
// Word search on grid: O(m*n * 4^L) where L = word length
```

### 5.8 Union-Find (Disjoint Set Union)

```java
// O(α(n)) ≈ O(1) amortized for both operations
class UnionFind {
    private int[] parent, rank;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i; // each is own parent
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]); // path compression!
        return parent[x];
    }

    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected (cycle!)
        // Union by rank:
        if (rank[px] < rank[py]) parent[px] = py;
        else if (rank[px] > rank[py]) parent[py] = px;
        else { parent[py] = px; rank[px]++; }
        return true;
    }

    boolean connected(int x, int y) { return find(x) == find(y); }
}

// Use for: number of connected components, detecting cycles,
//          Kruskal's MST algorithm, friend groups problems
```

### 5.9 Monotonic Stack

```java
// Use for: next greater/smaller element, stock span, histogram problems

// Next Greater Element: O(n)
int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores indices

    for (int i = 0; i < n; i++) {
        // Pop all elements smaller than current (current is their "next greater")
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}

// Largest Rectangle in Histogram: O(n)
int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();
    int maxArea = 0;
    int n = heights.length;
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];
        while (!stack.isEmpty() && heights[stack.peek()] > h) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        stack.push(i);
    }
    return maxArea;
}
```

### 5.10 Prefix Sum & Difference Array

```java
// Prefix Sum: precompute → O(1) range queries
int[] buildPrefix(int[] arr) {
    int[] prefix = new int[arr.length + 1];
    for (int i = 0; i < arr.length; i++)
        prefix[i + 1] = prefix[i] + arr[i];
    return prefix;
}
// Range sum [l, r]: prefix[r+1] - prefix[l]   O(1)!

// 2D Prefix Sum:
int[][] buildPrefix2D(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    int[][] prefix = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            prefix[i][j] = matrix[i-1][j-1]
                         + prefix[i-1][j]
                         + prefix[i][j-1]
                         - prefix[i-1][j-1];
    return prefix;
}
// Sum of rectangle [r1,c1] to [r2,c2]:
// prefix[r2+1][c2+1] - prefix[r1][c2+1] - prefix[r2+1][c1] + prefix[r1][c1]

// Subarray Sum Equals K (running sum + HashMap):
int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1); // empty prefix
    int sum = 0, count = 0;
    for (int num : nums) {
        sum += num;
        count += prefixCount.getOrDefault(sum - k, 0); // need sum-k to have appeared
        prefixCount.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

---

## PART 6: JAVA COLLECTIONS COMPLEXITY

```
Java Class          │ Internal Structure  │ Key Performance Notes
────────────────────┼─────────────────────┼──────────────────────────────────
ArrayList           │ Dynamic array       │ get O(1), add-end O(1)*, remove-mid O(n)
LinkedList          │ Doubly linked list  │ add-ends O(1), get O(n), BAD random access
ArrayDeque          │ Circular array      │ All end ops O(1). PREFER over Stack/LinkedList
PriorityQueue       │ Binary Min-Heap     │ poll/offer O(log n), peek O(1)
HashMap             │ Array + linked list │ get/put O(1) avg, O(n) worst
LinkedHashMap       │ HashMap + DLL       │ O(1) ops, maintains insertion order
TreeMap             │ Red-Black Tree      │ O(log n) ops, sorted by key
HashSet             │ HashMap (keys only) │ O(1) add/contains/remove
TreeSet             │ TreeMap (keys only) │ O(log n), sorted, first/last/floor/ceiling
ConcurrentHashMap   │ Segmented HashMap   │ Thread-safe, O(1) avg, no full lock
CopyOnWriteArrayList│ Array (copy on write│ O(1) reads, O(n) writes, great for read-heavy
```

### When to Use Which Collection?

```java
// List choice:
// Random access needed?          → ArrayList
// Frequent insert/delete at ends?→ ArrayDeque (not LinkedList!)
// Queue/Stack semantics?         → ArrayDeque (don't use Stack class)
// Thread-safe reads?             → CopyOnWriteArrayList

// Map choice:
// Fast lookup, unordered?        → HashMap
// Maintain insertion order?      → LinkedHashMap (LRU cache!)
// Sorted by key?                 → TreeMap
// Thread-safe concurrent?        → ConcurrentHashMap
// Bidirectional map?             → BiMap (Guava) or two HashMaps

// Set choice:
// Fast lookup, unordered?        → HashSet
// Sorted?                        → TreeSet (firstKey, tailSet, etc.)
// Insertion order?               → LinkedHashSet

// LRU Cache implementation with LinkedHashMap:
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LRUCache(int capacity) {
        super(capacity, 0.75f, true); // accessOrder = true
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity; // evict when full
    }
}
```

---

## PART 7: ALGORITHM OPTIMIZATION TECHNIQUES

### 7.1 Time Complexity Optimization

```java
// ❌ O(n²): nested loops
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        if (arr[i] + arr[j] == target) return true;

// ✅ O(n): HashSet
Set<Integer> seen = new HashSet<>();
for (int num : arr) {
    if (seen.contains(target - num)) return true;
    seen.add(num);
}

// ❌ O(n²): check all pairs for max sum subarray
// ✅ O(n): Kadane's Algorithm!
int maxSubArray(int[] nums) {
    int maxSum = nums[0], currentSum = nums[0];
    for (int i = 1; i < nums.length; i++) {
        currentSum = Math.max(nums[i], currentSum + nums[i]); // extend or restart
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}

// ❌ O(n) per query: range sum
// ✅ O(1) per query after O(n) build: prefix sum

// ❌ O(2^n): Fibonacci with pure recursion
// ✅ O(n): Memoization or tabulation (DP)
```

### 7.2 Space Optimization

```java
// DP: often only need last row/column
// ❌ O(m*n) space:
int[][] dp = new int[m + 1][n + 1];

// ✅ O(n) space (rolling array):
int[] dp = new int[n + 1]; // reuse single row
for (int i = 1; i <= m; i++) {
    for (int j = n; j >= 1; j--) {  // traverse backwards to avoid overwriting
        dp[j] = Math.max(dp[j], dp[j - weight[i]] + value[i]);
    }
}

// ✅ O(1) space for some DP (only need 2 values):
int prev = 0, curr = 1;
for (int i = 2; i <= n; i++) { int next = prev + curr; prev = curr; curr = next; }
```

### 7.3 Early Termination & Pruning

```java
// Binary Search: O(n) → O(log n)
// Short circuit evaluation:
if (list.isEmpty()) return;  // BEFORE expensive operations
if (!isValid()) return;

// In DP/Backtracking: prune invalid branches early
// In loops: break early when found

// String: StringBuilder for concatenation in loop
// ❌ O(n²): String + String in loop
String result = "";
for (String word : words) result += word; // creates new String each time!

// ✅ O(n): StringBuilder
StringBuilder sb = new StringBuilder();
for (String word : words) sb.append(word);
String result = sb.toString();
```

### 7.4 Bit Manipulation Tricks

```java
// Common bit tricks:
x & 1          // check if odd (1) or even (0)
x >> 1         // divide by 2 (faster than x/2)
x << 1         // multiply by 2
x & (x - 1)   // remove lowest set bit (count 1-bits with this!)
x & (-x)       // isolate lowest set bit
~x + 1         // negate (2's complement)
x ^ x          // = 0 (XOR with itself)
x ^ 0          // = x (XOR with 0)
x ^ y ^ y      // = x (XOR with same twice = identity)

// Find unique number in array where every other appears twice:
int findUnique(int[] nums) {
    int result = 0;
    for (int num : nums) result ^= num;  // O(n), O(1) space!
    return result;
}

// Count set bits (Hamming weight):
int countBits(int n) {
    int count = 0;
    while (n != 0) { n &= (n - 1); count++; } // remove lowest bit each time
    return count;
}

// Check power of 2:
boolean isPowerOf2(int n) { return n > 0 && (n & (n - 1)) == 0; }
```

---

## PART 8: PROBLEM RECOGNITION PATTERNS

```
Pattern Recognition: Given problem type → Which technique?

ARRAY/STRING:
  Subarray/substring problems         → Sliding Window
  Pairs/triples with condition        → Two Pointers / HashSet
  Range queries                       → Prefix Sum
  Sorted + O(log n) search           → Binary Search
  Next greater/smaller element        → Monotonic Stack
  Maximum subarray                    → Kadane's (DP)

TREE:
  Level-by-level processing           → BFS (Queue)
  Path sum, tree height, validate     → DFS (Recursion)
  Inorder traversal BST               → Sorted output
  LCA (Lowest Common Ancestor)        → Recursive DFS

GRAPH:
  Shortest path (unweighted)          → BFS
  Shortest path (weighted)            → Dijkstra (PriorityQueue)
  All shortest paths                  → Floyd-Warshall O(V³)
  Cycle detection                     → Union-Find / DFS
  Topological order                   → Kahn's BFS
  Connected components               → Union-Find / DFS
  Minimum Spanning Tree               → Kruskal (Union-Find) / Prim

OPTIMIZATION:
  "Min/Max number of X"               → DP or Greedy
  "Can we do it in K steps/cost?"     → Binary Search on answer
  "All possible combinations"         → Backtracking
  Overlapping subproblems             → DP (memoization)

COMMON INDICATORS:
  "Subarray" + "sum/max"              → Sliding Window or Prefix Sum + HashMap
  "K closest/largest/smallest"        → PriorityQueue (Heap)
  "Sorted array"                      → Binary Search / Two Pointers
  "Permutations/combinations/subsets" → Backtracking
  "Number of ways"                    → DP
  "Minimum/Maximum" + "at most K"     → Binary Search on answer
  "Connected components / islands"    → BFS/DFS / Union-Find
```

---

## PART 9: JAVA-SPECIFIC OPTIMIZATIONS

```java
// 1. Use int[] instead of Integer[] when possible (no boxing overhead)
int[] arr = new int[1000000]; // faster than Integer[]

// 2. Use arrays instead of ArrayList for known-size collections:
int[] result = new int[n]; // better than new ArrayList<>() for fixed size

// 3. Avoid auto-boxing in loops:
// ❌ Integer sum = 0; for (int x : list) sum += x; // auto-unbox every iteration!
// ✅ int sum = 0; for (int x : list) sum += x;

// 4. StringBuilder for string building:
StringBuilder sb = new StringBuilder(n); // pre-allocate capacity
for (char c : chars) sb.append(c);

// 5. Arrays.copyOf, System.arraycopy (faster than manual loop):
int[] copy = Arrays.copyOf(arr, arr.length);       // create copy
System.arraycopy(src, 0, dest, 0, src.length);     // fast native copy

// 6. Collections.unmodifiableXxx for read-only:
List<Integer> readOnly = Collections.unmodifiableList(mutableList);

// 7. Sort + Two Pointer instead of HashSet when memory constrained:
Arrays.sort(arr);
// Then use two pointers O(n) instead of HashSet O(n) but uses O(n) space

// 8. Integer cache: == for -128 to 127, .equals() always!
Integer a = 127, b = 127;  a == b // true (cached)
Integer c = 128, d = 128;  c == d // false! Use c.equals(d)

// 9. Stream vs Loop performance:
// - Sequential streams ≈ for-loop for simple operations
// - Parallel streams: good for CPU-bound, large datasets (> 10K elements)
// - For hot paths: prefer traditional for-loops over streams (less overhead)

// 10. String comparison:
"hello".equals(input);      // ✅ null-safe order
input.equals("hello");      // ❌ NPE if input is null
Objects.equals(a, b);       // ✅ null-safe both sides
```

---

## QUICK REFERENCE: TOP LeetCode Patterns

```
1. Two Sum → HashMap: seen.contains(target - x)
2. Max profit → single pass tracking min_price
3. Longest palindrome → expand from center / Manacher's
4. Valid parentheses → Stack
5. Merge intervals → sort by start, track end
6. Climbing stairs/house robber → DP
7. Binary search → lo + (hi - lo) / 2
8. Level order traversal → BFS Queue with level size snapshot
9. LRU Cache → LinkedHashMap
10. Word search → DFS + backtracking
11. Number of islands → BFS/DFS, Union-Find
12. Course schedule → Topological sort, cycle detection
13. Meeting rooms → Sort by start, track last end
14. Median of data stream → two heaps (maxHeap + minHeap)
15. Kth largest element → MinHeap of size k / QuickSelect

MUST-KNOW Algorithms:
  □ Binary Search (leftmost, rightmost, on-answer)
  □ BFS/DFS (grid, tree, graph)
  □ Sliding Window (fixed, variable)
  □ Two Pointers (opposite ends, same direction, fast/slow)
  □ Prefix Sum (1D, 2D, running sum)
  □ Monotonic Stack/Deque
  □ Dynamic Programming (1D, 2D, state machine)
  □ Union-Find
  □ Topological Sort
  □ Dijkstra's Shortest Path
```
