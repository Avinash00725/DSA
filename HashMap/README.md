
# 💡 Mastering Java HashMap: A Beginner's Guide with Examples

When working with data in Java, one of the most powerful and commonly used data structures is the **`HashMap`**. It allows you to store **key-value pairs**, making it perfect for use cases like frequency counting, grouping elements, caching results, and more.

In this blog, we’ll explore the **most useful methods** in `HashMap`, along with **real-life examples** and simple explanations.

---

## 🧠 What is a HashMap?

`HashMap<K, V>` is a class in Java that stores data in **(key, value)** format. Keys must be unique, and you can retrieve a value by its key in **constant time O(1)** (on average).

### ✅ Basic Syntax:
```java
Map<String, Integer> map = new HashMap<>();
```

---

## 🔑 Commonly Used HashMap Methods

### 1. `put(key, value)`
Adds a key-value pair to the map. If the key already exists, its value is updated.

```java
map.put("apple", 3);
map.put("banana", 5);
```

---

### 2. `get(key)`
Returns the value for the given key, or `null` if the key is not found.

```java
int value = map.get("apple");  // 3
```

---

### 3. `getOrDefault(key, defaultValue)`
Returns the value for the key if present, otherwise returns the default value you specify.

```java
int value = map.getOrDefault("orange", 0);  // returns 0
```

Frequency count:
```java
map.put(num, map.getOrDefault(num, 0) + 1);
```

---

### 4. `containsKey(key)`
Checks if the key exists in the map.

```java
if (map.containsKey("apple")) {
    System.out.println("Yes, we have apples!");
}
```

---

### 5. `putIfAbsent(key, value)`
Inserts the value only if the key is not already present.

```java
map.putIfAbsent("apple", 10);
```

---

### 6. `computeIfAbsent(key, k -> new ArrayList<>())`
Automatically inserts a new value (like a list) if key is missing.

```java
Map<Integer, List<Integer>> indexMap = new HashMap<>();
indexMap.computeIfAbsent(5, k -> new ArrayList<>()).add(2);
```

---

### 7. `entrySet()`
Returns a set of key-value pairs.

```java
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

---

### 8. `keySet()` and `values()`
```java
for (String key : map.keySet()) {
    System.out.println(key);
}

for (Integer val : map.values()) {
    System.out.println(val);
}
```

---

### 9. `remove(key)`
Removes a key and its value.

```java
map.remove("apple");
```

---

### 10. `size()` and `isEmpty()`
```java
int n = map.size();
boolean empty = map.isEmpty();
```

---

## 💡 Example: Frequency Count
```java
int[] nums = {1, 2, 2, 3, 1, 4, 2};
Map<Integer, Integer> freq = new HashMap<>();

for (int num : nums) {
    freq.put(num, freq.getOrDefault(num, 0) + 1);
}
System.out.println(freq); // {1=2, 2=3, 3=1, 4=1}
```

---

## 💡 Example: Group Indices
```java
int[] arr = {2, 3, 2, 4, 3};
Map<Integer, List<Integer>> indexMap = new HashMap<>();

for (int i = 0; i < arr.length; i++) {
    indexMap.computeIfAbsent(arr[i], k -> new ArrayList<>()).add(i);
}
System.out.println(indexMap); // {2=[0, 2], 3=[1, 4], 4=[3]}
```

---

## 🔁 Quick Reference Table

| Method | What it does |
|--------|---------------|
| `put(k, v)` | Add/update entry |
| `get(k)` | Get value by key |
| `getOrDefault(k, default)` | Return value or fallback |
| `containsKey(k)` | Check if key exists |
| `putIfAbsent(k, v)` | Add only if key missing |
| `computeIfAbsent(k, func)` | Auto-initialize and add |
| `entrySet()` | Iterate over entries |
| `keySet()` | Get all keys |
| `values()` | Get all values |
| `remove(k)` | Delete entry |
| `size()` / `isEmpty()` | Count / Check empty |

---

**Happy Coding!** 🧑‍💻🚀
