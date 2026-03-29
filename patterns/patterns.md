# DSA Patterns Reference — Goldman Sachs Prep
**Language:** C++ | **Started:** March 2026 | **Target:** 300 problems by June 30

---

## PROGRESS TRACKER

| Topic | Problems | Status |
|-------|----------|--------|
| Arrays & Hashing | 8/8 | ✅ COMPLETE |
| Two Pointers | 4/15 | 🔄 In Progress |
| Sliding Window | 4/15 | 🔄 In Progress |
| Stack & Queue | 4/20 | 🔄 In Progress |
| Binary Search | 4/15 | 🔄 In Progress |
| Linked Lists | 4/20 | 🔄 In Progress |
| Trees | 4/35 | 🔄 In Progress |
| Graphs | 0/30 | ⬜ |
| Heaps | 0/15 | ⬜ |
| Dynamic Programming | 0/60 | ⬜ |
| Greedy | 0/15 | ⬜ |
| Backtracking | 0/15 | ⬜ |
| Goldman-tagged | 0/10 | ⬜ |

**Total: 32 / 300**

---

## THE 4 CORE MENTAL MODELS

Before writing any code, ask yourself which model applies:

```
Model 1: "Have I seen this before?"         → unordered_set
Model 2: "Find pair satisfying condition"   → unordered_map<value, index>
Model 3: "Count frequencies"                → unordered_map<element, count>
Model 4: "Group by shared property"         → unordered_map<key, vector<elements>>
```

---

## THE 5 QUESTIONS FOR HARD PROBLEMS

When stuck, work through these in order:

```
1. What is the brute force? (always start here)
2. What work is being repeated?
3. Can I precompute something to avoid that repetition?
4. Can I reduce space usage?
5. Does the solution satisfy all constraints and edge cases?
```

---

## C++ QUICK REFERENCE

```cpp
// unordered_set
unordered_set<int> st;
unordered_set<int> st(nums.begin(), nums.end());  // initialize from vector
st.insert(x);
st.count(x);      // returns 1 if exists, 0 if not

// unordered_map
unordered_map<int, int> mp;
mp[key] = value;
mp.count(key);    // returns 1 if exists, 0 if not
for(auto& [k, v] : mp) { }  // iterate key-value pairs

// Frequency array (faster than map for fixed charset)
vector<int> freq(256, 0);
freq[ch]++;

// Sort with custom comparator
sort(v.begin(), v.end(), [](const pair<int,int>& a, const pair<int,int>& b) {
    return a.second > b.second;  // descending by second
});
```

---

## ══════════════════════════════════
## TOPIC 1: ARRAYS & HASHING ✅
## ══════════════════════════════════

---

### Problem 1 — Two Sum (Easy) ✅
**Leetcode:** #1 | **Time:** O(n) | **Space:** O(n)

**Pattern:** Hash map complement lookup

**Trigger words:** "two numbers that add to target", "find pair", "indices of two numbers"

**Key insight:**
For each number, check if its complement (target - num) already exists in the map.
Check FIRST, then store. Never store then check — you'd match a number with itself.

```cpp
unordered_map<int, int> seen;  // value → index
for(int i = 0; i < nums.size(); i++) {
    int complement = target - nums[i];
    if(seen.count(complement)) {
        return {seen[complement], i};
    }
    seen[nums[i]] = i;  // store AFTER checking
}
```

**Goldman follow-up:** "What if there are multiple valid pairs?" → Return all pairs, push to result vector.

---

### Problem 2 — Contains Duplicate (Easy) ✅
**Leetcode:** #217 | **Time:** O(n) | **Space:** O(n)

**Pattern:** "Have I seen this before?" → unordered_set

**Trigger words:** "contains duplicate", "any element appears more than once"

```cpp
unordered_set<int> seen;
for(int num : nums) {
    if(seen.count(num)) return true;
    seen.insert(num);
}
return false;
```

**Alternative O(1) space:** Sort array, check adjacent elements. But O(n log n) time.

---

### Problem 3 — Valid Anagram (Easy) ✅
**Leetcode:** #242 | **Time:** O(n) | **Space:** O(1)*

**Pattern:** Frequency counting with fixed-size array

**Trigger words:** "anagram", "same characters", "rearrangement"

**Key insight:**
Use `vector<int> freq(256, 0)` for fixed charset — faster than unordered_map.
Increment for string s, decrement for string t. If any value != 0, not an anagram.

```cpp
if(s.size() != t.size()) return false;
vector<int> freq(256, 0);
for(int i = 0; i < s.size(); i++) {
    freq[s[i]]++;
    freq[t[i]]--;
}
for(int count : freq) {
    if(count != 0) return false;
}
return true;
```

*O(1) space because freq array is fixed size 256, independent of input size.

---

### Problem 4 — Group Anagrams (Medium) ✅
**Leetcode:** #49 | **Time:** O(n * k log k) | **Space:** O(n)

**Pattern:** Group by shared property → unordered_map<key, vector<elements>>

**Trigger words:** "group", "categorize", "anagrams together"

**Key insight:**
All anagrams have the same sorted form. Use sorted word as map key.

```cpp
unordered_map<string, vector<string>> groups;
for(string& word : strs) {
    string key = word;
    sort(key.begin(), key.end());
    groups[key].push_back(word);
}
vector<vector<string>> result;
for(auto& [key, group] : groups) {
    result.push_back(group);
}
return result;
```

**Goldman follow-up:** "What if strings are very long?" → Use frequency array as key instead of sorting.

---

### Problem 5 — Top K Frequent Elements (Medium) ✅
**Leetcode:** #347 | **Time:** O(n log n) | **Space:** O(n)

**Pattern:** Frequency map + sort by value

**Trigger words:** "top k frequent", "k most common", "k most popular"

```cpp
unordered_map<int, int> freq;
for(int num : nums) freq[num]++;

vector<pair<int,int>> freqVec(freq.begin(), freq.end());
sort(freqVec.begin(), freqVec.end(), [](const pair<int,int>& a, const pair<int,int>& b) {
    return a.second > b.second;
});

vector<int> result;
for(int i = 0; i < k; i++) result.push_back(freqVec[i].first);
return result;
```

**Optimal O(n log k):** Use a min-heap of size k. For Goldman OA, n log n is sufficient.

---

### Problem 6 — Product of Array Except Self (Medium) ✅
**Leetcode:** #238 | **Time:** O(n) | **Space:** O(1)*

**Pattern:** Two-pass prefix/suffix product

**Trigger words:** "product except self", "product of all other elements", "without division"

**Key insight:**
answer[i] = (product of everything LEFT of i) × (product of everything RIGHT of i).
Two separate passes — no division needed.

```cpp
int n = nums.size();
vector<int> result(n, 1);

int leftProduct = 1;
for(int i = 0; i < n; i++) {
    result[i] = leftProduct;
    leftProduct *= nums[i];
}

int rightProduct = 1;
for(int i = n-1; i >= 0; i--) {
    result[i] *= rightProduct;
    rightProduct *= nums[i];
}
return result;
```

*O(1) extra space because output array doesn't count.

**Goldman follow-up:** "What if there are zeros?" → Logic handles it naturally.

---

### Problem 7 — Valid Sudoku (Medium) ✅
**Leetcode:** #36 | **Time:** O(1)* | **Space:** O(1)*

**Pattern:** Set validation per group

**Trigger words:** "validate grid", "no repeats in row/col/box"

**Key insight:**
Box index formula: `(row/3)*3 + (col/3)` maps any cell to its 3×3 box (0–8).

```cpp
vector<unordered_set<char>> rows(9), cols(9), boxes(9);

for(int r = 0; r < 9; r++) {
    for(int c = 0; c < 9; c++) {
        char val = board[r][c];
        if(val == '.') continue;

        int boxIdx = (r/3)*3 + (c/3);

        if(rows[r].count(val) || cols[c].count(val) || boxes[boxIdx].count(val))
            return false;

        rows[r].insert(val);
        cols[c].insert(val);
        boxes[boxIdx].insert(val);
    }
}
return true;
```

*O(1) because board is always fixed 9×9.

---

### Problem 8 — Longest Consecutive Sequence (Medium) ✅
**Leetcode:** #128 | **Time:** O(n) | **Space:** O(n)

**Pattern:** Set + sequence start detection

**Trigger words:** "longest consecutive sequence", "consecutive integers", "O(n) required"

**Key insight:**
A number is a sequence START only if `(num-1)` does NOT exist in the set.
Only count sequences from their start → avoids recounting.
Each element enters the while loop at most once total → amortized O(n).

```cpp
unordered_set<int> st(nums.begin(), nums.end());
int maxLen = 0;

for(int num : st) {              // ⚠️ ITERATE OVER SET, NOT nums
    if(!st.count(num - 1)) {
        int current = num;
        int length = 1;
        while(st.count(current + 1)) {
            current++;
            length++;
        }
        maxLen = max(maxLen, length);
    }
}
return maxLen;
```

**⚠️ CRITICAL BUG TO AVOID:**
```cpp
for(int num : nums)  // ❌ TLE — duplicates cause while loop to repeat
for(int num : st)    // ✅ Correct — each unique value processed once
```

**Why O(n) not O(n²):**
The while loop across ALL iterations visits each element at most once total.
Elements that are not sequence starts are skipped in the outer loop and visited
inside the while loop exactly once. Total work = O(n).

**Goldman follow-up:**
Q: "Isn't the nested while loop O(n²)?"
A: "No — each element enters the while loop at most once total across all outer
   loop iterations. It's amortized O(n)."

---

## ══════════════════════════════════
## TOPIC 2: TWO POINTERS
## ══════════════════════════════════

*Coming up — Day 3*

**Core idea:** Two indices moving through array, usually from opposite ends or same direction.

**When to use:**
- Array is sorted (or can be sorted)
- Finding pairs/triplets with a sum target
- Palindrome checks
- Removing duplicates in-place

**Problems coming:**
- Valid Palindrome (Easy)
- Two Sum II — Sorted Array (Medium)
- 3Sum (Medium)
- Container With Most Water (Medium)

---

## INTERVIEW COMMUNICATION TEMPLATES

**Explaining amortized complexity:**
"The outer loop runs O(n) times. Although there's a nested while loop, each element
enters it at most once total across all iterations. So total work is O(n). This is
amortized analysis."

**When you're stuck:**
"Let me start with brute force to make sure I understand the problem...
[explain O(n²) solution]... Now I'm looking for redundant work I can eliminate
with a hash map / two pointers / prefix sum..."

**Explaining your approach:**
"I'm going to use [data structure] because [specific reason]. The key insight is
[one sentence]. This gives us [time] time and [space] space."

---

## PATTERN TRIGGERS CHEAT SHEET

| If you see this... | Use this pattern |
|--------------------|-----------------|
| "two numbers sum to X" | Hash map complement |
| "contains duplicate" | Hash set |
| "anagram" / "same characters" | Frequency array |
| "group by" / "categorize" | Hash map of lists |
| "top K frequent" | Frequency map + sort/heap |
| "product except self" / "no division" | Prefix/suffix two pass |
| "validate grid" / "no repeats in groups" | Set per group |
| "longest consecutive" / "O(n) required" | Set + start detection |
| "sorted array" + "find pair" | Two pointers |
| "palindrome" | Two pointers from ends |
| "subarray sum" / "window" | Sliding window |
| "sorted search" | Binary search |

---

*Last updated: Day 8 — Trees started (4/35)*
*Next update: Day 9 — Trees continued*


## ══════════════════════════════════
## TOPIC 2: TWO POINTERS ✅
## ══════════════════════════════════

---

### Problem 9 — Valid Palindrome (Easy) ✅
**Leetcode:** #125 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Two pointers from ends, skip non-alphanumeric on the fly

**Trigger words:** "palindrome", "reads same forward and backward"

**Key insight:**
Don't preprocess the string — use two pointers on the original string and skip
invalid characters inside the loop. Each character visited at most once → O(n).

```cpp
bool isPalindrome(string s) {
    int l = 0, r = s.size() - 1;
    while(l < r) {
        while(l < r && !isalnum(s[l])) l++;  // skip non-alphanumeric
        while(l < r && !isalnum(s[r])) r--;  // skip non-alphanumeric
        if(tolower(s[l]) != tolower(s[r])) return false;
        l++;
        r--;
    }
    return true;
}
```

**⚠️ Common mistake:** Preprocessing string into new cleaned string → O(n) space.
True two pointers uses O(1) space by skipping inline.

**Goldman follow-up:**
Q: "Don't the nested while loops make this O(n²)?"
A: "No — l and r each travel at most n steps total across the entire run.
   Inner loops don't restart, they continue moving the same pointers. O(n) amortized."

---

### Problem 10 — Two Sum II (Medium) ✅
**Leetcode:** #167 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Two pointers from ends on sorted array

**Trigger words:** "sorted array", "find pair", "O(1) space"

**Key insight:**
Sorted order gives directional information. Sum too big → move r left (need smaller).
Sum too small → move l right (need bigger). Hash map not needed.

```cpp
vector<int> twoSum(vector<int>& numbers, int target) {
    int l = 0, r = numbers.size() - 1;
    while(l < r) {
        int sum = numbers[l] + numbers[r];
        if(sum > target) r--;
        else if(sum < target) l++;
        else return {l+1, r+1};  // 1-indexed
    }
    return {};
}
```

**Why not hash map?** Problem requires O(1) space. Sorted array + O(1) space = always two pointers.

---

### Problem 11 — 3Sum (Medium) ✅
**Leetcode:** #15 | **Time:** O(n²) | **Space:** O(1)*

**Pattern:** Sort + fix one element + Two Sum II on remainder

**Trigger words:** "triplets that sum to zero", "three numbers", "no duplicate triplets"

**Key insight:**
Reduce 3-variable problem to 2-variable problem you already know.
Fix nums[i], run Two Sum II on nums[i+1..n-1] with target = -nums[i].

```cpp
vector<vector<int>> threeSum(vector<int>& nums) {
    vector<vector<int>> result;
    sort(nums.begin(), nums.end());
    int n = nums.size();

    for(int i = 0; i < n-2; i++) {
        if(nums[i] > 0) break;                      // optimization: all positive, skip
        if(i > 0 && nums[i] == nums[i-1]) continue; // skip duplicate i

        int j = i+1, k = n-1;
        while(j < k) {
            int sum = nums[i] + nums[j] + nums[k];
            if(sum < 0) j++;
            else if(sum > 0) k--;
            else {
                result.push_back({nums[i], nums[j], nums[k]});
                while(j < k && nums[j] == nums[j+1]) j++;  // skip duplicate j
                while(j < k && nums[k] == nums[k-1]) k--;  // skip duplicate k
                j++;
                k--;
            }
        }
    }
    return result;
}
```

**Duplicate handling — 3 places:**
```
1. Skip duplicate i:  if(i>0 && nums[i]==nums[i-1]) continue
2. Skip duplicate j:  while(j<k && nums[j]==nums[j+1]) j++
3. Skip duplicate k:  while(j<k && nums[k]==nums[k-1]) k--
```

*O(1) extra space, output array doesn't count.

---

### Problem 12 — Container With Most Water (Medium) ✅
**Leetcode:** #11 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Two pointers, move the limiting factor

**Trigger words:** "container", "most water", "maximum area"

**Key insight:**
Area = min(height[l], height[r]) × (r-l).
Always move the shorter pointer — moving the taller one can only decrease area.

```cpp
int maxArea(vector<int>& height) {
    int l = 0, r = height.size()-1, maxArea = 0;
    while(l < r) {
        int area = min(height[l], height[r]) * (r-l);
        maxArea = max(maxArea, area);
        if(height[l] <= height[r]) l++;
        else r--;
    }
    return maxArea;
}
```

**Goldman follow-up:**
Q: "Why move the shorter pointer and not the taller one?"
A: "Area is limited by the shorter side. Moving the taller pointer inward decreases
   width with no chance of height improvement — guaranteed worse. Moving the shorter
   pointer is the only chance to find a taller line that compensates for lost width."

---

## TWO POINTERS — PATTERN SUMMARY

```
Sorted array + find pair + O(1) space  → pointers from both ends
Palindrome / string validation          → pointers from both ends, skip invalid chars
3 numbers summing to target             → fix one + two pointers on rest
Maximize area / range problem           → move the limiting factor
```

**Amortized O(n) rule (applies to all two pointer problems):**
Each element is visited at most once by either pointer.
Nested loops don't mean O(n²) if pointers never restart.


## ══════════════════════════════════
## TOPIC 3: SLIDING WINDOW ✅
## ══════════════════════════════════

---

### Core Template

```cpp
int l = 0;
for(int r = 0; r < n; r++) {
    // expand window by including s[r]

    while(/* window condition violated */) {
        // shrink from left
        l++;
    }

    // window is valid here — update answer
    result = max(result, r - l + 1);
}
```

**Golden rule:** r always moves forward. l only moves forward when window breaks condition.
**Window size:** always r - l + 1. Never use a separate counter.
**Amortized O(n):** each element enters and exits window at most once.

---

### Problem 13 — Best Time to Buy and Sell Stock (Easy) ✅
**Leetcode:** #121 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Simplest sliding window — track minimum price seen so far

**Trigger words:** "buy and sell stock", "maximize profit", "single transaction"

**Key insight:**
l = cheapest buy day. r = current sell day.
If prices[r] < prices[l] → found cheaper buy, update l.
Otherwise calculate profit and track max.
No shrinking needed — simplest sliding window.

```cpp
int maxProfit(vector<int>& prices) {
    int l = 0, maxx = 0;
    for(int r = 1; r < prices.size(); r++) {
        if(prices[r] < prices[l]) l = r;
        else maxx = max(maxx, prices[r] - prices[l]);
    }
    return maxx;
}
```

**Key lesson:** Let the for loop own r. Only manage l manually inside the loop.

---

### Problem 14 — Longest Substring Without Repeating Characters (Medium) ✅
**Leetcode:** #3 | **Time:** O(n) | **Space:** O(1)*

**Pattern:** Sliding window + set for O(1) duplicate detection

**Trigger words:** "longest substring", "no repeating characters", "unique characters"

**Key insight:**
Use unordered_set to track characters in current window.
Duplicate found → shrink from left: erase s[l] FIRST, then l++.

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_set<char> st;
    int l = 0, maxx = 0;
    for(int r = 0; r < s.size(); r++) {
        while(st.count(s[r])) {
            st.erase(s[l]);   // erase FIRST
            l++;              // then increment
        }
        st.insert(s[r]);
        maxx = max(maxx, r - l + 1);
    }
    return maxx;
}
```

**⚠️ Common bug:** Erasing s[l] AFTER incrementing l → erases wrong character.
*O(1) space because charset is fixed size 26/256.

---

### Problem 15 — Longest Repeating Character Replacement (Medium) ✅
**Leetcode:** #424 | **Time:** O(n) | **Space:** O(1)*

**Pattern:** Sliding window + frequency map + maxFreq trick

**Trigger words:** "replace k characters", "longest substring same letter", "at most k replacements"

**Key insight:**
Window is valid when: (window size) - (most frequent char count) ≤ k
Because: chars to replace = window size - max frequency

```cpp
int characterReplacement(string s, int k) {
    unordered_map<char, int> freq;
    int l = 0, maxFreq = 0, maxx = 0;
    for(int r = 0; r < s.size(); r++) {
        freq[s[r]]++;
        maxFreq = max(maxFreq, freq[s[r]]);
        while((r - l + 1) - maxFreq > k) {
            freq[s[l]]--;
            l++;
        }
        maxx = max(maxx, r - l + 1);
    }
    return maxx;
}
```

**maxFreq trick:** Never decrease maxFreq even when shrinking. We only care about
finding windows BIGGER than our current best. If maxFreq can't grow, window can't grow.

*O(1) space because only 26 uppercase letters.

---

### Problem 16 — Minimum Window Substring (Hard) ✅
**Leetcode:** #76 | **Time:** O(n) | **Space:** O(1)*

**Pattern:** Sliding window + two frequency maps + formed/required tracking

**Trigger words:** "minimum window", "contains all characters of t", "smallest substring"

**Key insight:**
This problem FLIPS the usual logic:
- Window INVALID → expand r
- Window VALID   → shrink l (try to minimize)

Track formed = how many distinct chars are fully satisfied (have[c] >= need[c]).
When formed == required → valid window, record answer then shrink.

```cpp
string minWindow(string s, string t) {
    unordered_map<char, int> need, have;
    for(char x : t) need[x]++;

    int l = 0, formed = 0, required = need.size();
    int minLen = INT_MAX, minL = 0;

    for(int r = 0; r < s.size(); r++) {
        have[s[r]]++;
        if(need.count(s[r]) && have[s[r]] == need[s[r]])
            formed++;

        while(formed == required) {
            if((r - l + 1) < minLen) {   // update answer BEFORE shrinking
                minLen = r - l + 1;
                minL = l;
            }
            have[s[l]]--;                // decrement, don't erase
            if(need.count(s[l]) && have[s[l]] < need[s[l]])
                formed--;
            l++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minL, minLen);
}
```

**⚠️ Critical bugs to avoid:**
```
1. Fill need from t, NOT s
2. Compare (r-l+1) < minLen, NOT < INT_MAX
3. have[s[l]]-- NOT have.erase(s[l]) → erase breaks the map
4. Update answer BEFORE shrinking, not after
```

**Why INT_MAX:** Sentinel value meaning "no valid window found yet."
Any real window size < INT_MAX → first valid window always updates minLen.
If no valid window → minLen stays INT_MAX → return "".

*O(1) space because only 26/256 possible characters.

---

## SLIDING WINDOW — PATTERN SUMMARY

```
Simple minimum tracking          → l = best index, no shrinking needed
No repeats in window             → set, shrink when duplicate found
k replacements allowed           → freq map, (size - maxFreq) <= k
Contains all chars of t          → two freq maps, formed == required
```

**Two types:**
```
Type 1 — Fixed size:    slide window of size k across array
Type 2 — Variable size: expand r until invalid, shrink l until valid
```

**Universal rules:**
```
window size        = r - l + 1         (never use separate counter)
expand condition   = window invalid    (most problems)
shrink condition   = window valid      (minimum window problems)
amortized O(n)     = each element enters and exits window at most once
```


## ══════════════════════════════════
## TOPIC 4: STACK & QUEUE ✅
## ══════════════════════════════════

---

### C++ Stack & Queue Reference

```cpp
// Stack (LIFO)
stack<int> st;
st.push(x);       // add to top
st.top();         // peek top
st.pop();         // remove top
st.empty();       // check if empty
st.size();        // size

// Queue (FIFO)
queue<int> q;
q.push(x);        // add to back
q.front();        // peek front
q.pop();          // remove front
q.empty();        // check if empty
```

---

### Problem 17 — Valid Parentheses (Easy) ✅
**Leetcode:** #20 | **Time:** O(n) | **Space:** O(n)

**Pattern:** Stack + map for bracket matching

**Trigger words:** "valid parentheses", "balanced brackets", "matching brackets"

**Key insight:**
Most recently opened bracket must be closed first → stack.
Map opener to closer for O(1) match checking.
At end, stack must be empty — unclosed openers = invalid.

```cpp
bool isValid(string s) {
    stack<char> st;
    unordered_map<char, char> mp;
    mp['('] = ')';
    mp['['] = ']';
    mp['{'] = '}';

    for(char c : s) {
        if(mp.count(c)) {
            st.push(c);           // opener → push
        } else {
            if(st.empty() || mp[st.top()] != c) return false;
            st.pop();             // closer → match and pop
        }
    }
    return st.empty();            // unmatched openers = false
}
```

**3 edge cases:**
```
"(]"   → mismatched types    → mp[st.top()] != c → false
"([)]" → wrong order         → same check catches it
"((("  → unclosed openers    → st.empty() at end → false
```

---

### Problem 18 — Min Stack (Medium) ✅
**Leetcode:** #155 | **Time:** O(1) all ops | **Space:** O(n)

**Pattern:** Stack of pairs — each element carries its minimum

**Trigger words:** "min stack", "getMin in O(1)", "minimum element constant time"

**Key insight:**
Each element remembers the minimum of everything at or below it.
Use stack<pair<int,int>> where first=value, second=min at this level.
getMin() = st.top().second — always O(1), no scanning.

```cpp
class MinStack {
    stack<pair<int, int>> st;
public:
    void push(int val) {
        int curMin = st.empty() ? val : min(val, st.top().second);
        st.push({val, curMin});
    }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```

**Trace:**
```
push(-2) → (-2, -2)
push(0)  → (0, -2)
push(-3) → (-3, -3)
getMin() → -3 ✅
pop()
getMin() → -2 ✅
```

---

### Problem 19 — Evaluate Reverse Polish Notation (Medium) ✅
**Leetcode:** #150 | **Time:** O(n) | **Space:** O(n)

**Pattern:** Stack for operand storage

**Trigger words:** "reverse polish notation", "RPN", "postfix expression"

**Key insight:**
Number → push. Operator → pop top two, apply, push result.
Order matters for - and /: first operand is deeper in stack.

```cpp
int evalRPN(vector<string>& tokens) {
    stack<int> st;
    for(string& token : tokens) {
        if(token == "+" || token == "-" || token == "*" || token == "/") {
            int val = st.top(); st.pop();    // second operand
            if(token == "+") st.push(st.top() + val);
            else if(token == "-") st.push(st.top() - val);
            else if(token == "*") st.push(st.top() * val);
            else st.push(st.top() / val);
        } else {
            st.push(stoi(token));
        }
    }
    return st.top();
}
```

**⚠️ Order for - and /:**
```
tokens: ["5", "3", "-"]  → answer should be 5-3=2, not 3-5=-2
val = st.top() = 3  (pop this first)
st.top() = 5
result = st.top() - val = 5 - 3 = 2 ✅
```

---

### Problem 20 — Daily Temperatures (Medium) ✅
**Leetcode:** #739 | **Time:** O(n) | **Space:** O(n)

**Pattern:** Monotonic Stack — next greater element

**Trigger words:** "next warmer day", "next greater element", "days until"

**Key insight:**
Stack stores indices of days WAITING for a warmer day.
Stack stays in decreasing temperature order (monotonic).
When warmer day found → resolve all waiting days in one while loop.

```cpp
vector<int> dailyTemperatures(vector<int>& temperatures) {
    int n = temperatures.size();
    vector<int> res(n, 0);
    stack<int> st;             // stores indices

    for(int i = 0; i < n; i++) {
        while(!st.empty() && temperatures[i] > temperatures[st.top()]) {
            int idx = st.top();
            st.pop();
            res[idx] = i - idx;    // days waited
        }
        st.push(i);
    }
    return res;
}
```

**Why store indices not values:**
Need to calculate distance (i - idx) AND access temperature.
Index gives you both: temperatures[idx] and the position itself.

**Unresolved days:** Stay in stack at end → res stays 0 (default). ✅

---

## STACK & QUEUE — PATTERN SUMMARY

```
Bracket matching / undo operations    → stack
getMin/getMax in O(1)                 → stack of pairs
Postfix/RPN evaluation                → stack for operands
Next greater/smaller element          → monotonic stack
BFS / level order traversal           → queue (coming in Trees topic)
```

**Monotonic Stack trigger:**
```
"next greater element"     → monotonic stack (increasing from bottom)
"next smaller element"     → monotonic stack (decreasing from bottom)
"days until warmer"        → monotonic stack
"previous greater"         → iterate right to left
```

**Key rule for monotonic stack:**
Stack stores INDICES not values.
Index gives you both the value (arr[idx]) and the position (idx).


## ══════════════════════════════════
## TOPIC 5: BINARY SEARCH ✅
## ══════════════════════════════════

---

### Two Types of Binary Search

```
Type 1 — Search FOR a value IN the array (exact match)
→ l <= r, return mid when found, return -1 if not found

Type 2 — Search for MINIMUM valid value in a RANGE (answer space)
→ l < r, r=mid when valid, l=mid+1 when invalid, return l at end
```

---

### Core Templates

```cpp
// Type 1 — Exact search
int l = 0, r = n-1;
while(l <= r) {
    int mid = l + (r-l)/2;
    if(nums[mid] == target) return mid;
    else if(nums[mid] < target) l = mid+1;
    else r = mid-1;
}
return -1;

// Type 2 — Minimum valid answer
int l = minPossible, r = maxPossible;
while(l < r) {
    int mid = l + (r-l)/2;
    if(condition(mid)) r = mid;      // works, try smaller
    else l = mid+1;                  // doesn't work, go larger
}
return l;
```

**Always use `l + (r-l)/2` not `(l+r)/2` — overflow prevention.**

---

### Problem 21 — Binary Search (Easy) ✅
**Leetcode:** #704 | **Time:** O(log n) | **Space:** O(1)

**Pattern:** Type 1 — exact search on sorted array

```cpp
int search(vector<int>& nums, int target) {
    int l = 0, r = nums.size()-1;
    while(l <= r) {
        int mid = l + (r-l)/2;
        if(nums[mid] == target) return mid;
        else if(nums[mid] < target) l = mid+1;
        else r = mid-1;
    }
    return -1;
}
```

**Two details that kill people:**
```
1. l <= r not l < r  → l < r misses answer when l == r
2. mid+1 and mid-1   → without these you get infinite loop
```

---

### Problem 22 — Search a 2D Matrix (Medium) ✅
**Leetcode:** #74 | **Time:** O(log(m*n)) | **Space:** O(1)

**Pattern:** Flatten 2D matrix to 1D virtually, single binary search

**Trigger words:** "sorted matrix", "each row sorted", "first of row > last of previous"

**Key insight:**
Matrix is a disguised sorted 1D array. Index mid maps to:
```
row = mid / n
col = mid % n
```

```cpp
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int m = matrix.size(), n = matrix[0].size();
    int l = 0, r = m*n-1;
    while(l <= r) {
        int mid = l + (r-l)/2;
        int val = matrix[mid/n][mid%n];
        if(val == target) return true;
        else if(val < target) l = mid+1;
        else r = mid-1;
    }
    return false;
}
```

**Index mapping intuition:**
```
row = mid / n  → how many complete rows fit before this index
col = mid % n  → remainder = position within that row
Same as: 125 seconds → 125/60=2 minutes, 125%60=5 seconds
```

**⚠️ Common mistake:** Binary search per row → O(m log n). Not optimal.
Single binary search on flattened index → O(log(m*n)). ✅

---

### Problem 23 — Koko Eating Bananas (Medium) ✅
**Leetcode:** #875 | **Time:** O(n log m) | **Space:** O(1)

**Pattern:** Type 2 — binary search on answer space

**Trigger words:** "minimum speed/capacity/days", "find minimum k such that"

**Key insight:**
Don't search the array — search the ANSWER SPACE.
Speeds form a monotonic pattern: ❌❌❌✅✅✅
Binary search finds the boundary between ❌ and ✅.

```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int l = 1, r = *max_element(piles.begin(), piles.end());
    while(l < r) {
        int mid = l + (r-l)/2;
        int totalH = 0;
        for(int pile : piles) {
            totalH += (pile + mid - 1) / mid;  // ceiling division
        }
        if(totalH <= h) r = mid;    // works, try slower
        else l = mid+1;             // too slow, go faster
    }
    return l;
}
```

**Ceiling division trick:**
```
ceil(pile/k) = (pile + k - 1) / k
C++ integer division truncates — this formula rounds up without ceil()
Example: ceil(7/4) = (7+3)/4 = 10/4 = 2 ✅
```

**Answer space BS boundaries:**
```
l = 1            (minimum possible speed)
r = max(piles)   (eating biggest pile in 1 hour)
return l         (converged on minimum valid speed)
```

---

### Problem 24 — Find Minimum in Rotated Sorted Array (Medium) ✅
**Leetcode:** #153 | **Time:** O(log n) | **Space:** O(1)

**Pattern:** Binary search with rotation point detection

**Trigger words:** "rotated sorted array", "find minimum", "O(log n)"

**Key insight:**
Compare nums[mid] with nums[r] to determine which side of rotation you're on.
If nums[mid] > nums[r] → mid is in left sorted portion → minimum is RIGHT
If nums[mid] <= nums[r] → mid is in right portion → minimum is LEFT (or mid itself)

```cpp
int findMin(vector<int>& nums) {
    int l = 0, r = nums.size()-1;
    while(l < r) {
        int mid = l + (r-l)/2;
        if(nums[mid] > nums[r]) l = mid+1;  // min in right half
        else r = mid;                        // min in left half (including mid)
    }
    return nums[l];
}
```

**Why compare with nums[r] not nums[l]:**
nums[r] is always in the unsorted right portion where minimum lives.
Comparing mid against r tells you which side of the rotation point you're on.

**⚠️ Critical:** Use `r = mid` not `r = mid-1` — mid could BE the minimum.

---

## BINARY SEARCH — PATTERN SUMMARY

```
Search value in sorted array          → Type 1: l<=r, return mid
Search in 2D sorted matrix            → flatten with mid/n, mid%n
Find minimum valid k                  → Type 2: l<r, r=mid or l=mid+1
Find minimum in rotated array         → compare mid with r, r=mid
```

**Trigger for answer space binary search:**
```
"minimum speed/days/capacity such that..."
"find smallest k where condition holds"
"minimize the maximum / maximize the minimum"
→ All signal Type 2 binary search on answer space
```

**Key differences Type 1 vs Type 2:**
```
             Type 1          Type 2
Loop:        l <= r          l < r
Found:       return mid      r = mid
Not found:   return -1       l = mid+1
Return:      -1 or mid       l (converged answer)
```


## ══════════════════════════════════
## TOPIC 6: LINKED LISTS ✅
## ══════════════════════════════════

---

### Core Linked List Operations

```cpp
// Traversal
ListNode* curr = head;
while(curr != nullptr) {
    // process curr->val
    curr = curr->next;
}

// Dummy node pattern (for construction problems)
ListNode dummy(0);
ListNode* curr = &dummy;
// build list...
return dummy.next;

// Slow/Fast pointers
ListNode *slow = head, *fast = head;
while(fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
}
// slow is at middle when loop ends
```

---

### Problem 25 — Reverse Linked List (Easy) ✅
**Leetcode:** #206 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Three pointers — prev, curr, nex

**Trigger words:** "reverse linked list", "reverse order"

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr, *curr = head;
    while(curr != nullptr) {
        ListNode* nex = curr->next;  // save next BEFORE overwriting
        curr->next = prev;           // reverse the link
        prev = curr;                 // move prev forward
        curr = nex;                  // move curr forward
    }
    return prev;                     // prev is new head
}
```

**Trace:**
```
1→2→3→NULL
Step 1: nex=2, 1→NULL, prev=1, curr=2
Step 2: nex=3, 2→1→NULL, prev=2, curr=3
Step 3: nex=NULL, 3→2→1→NULL, prev=3, curr=NULL
return prev = 3 ✅
```

**⚠️ Always save next BEFORE overwriting curr->next — otherwise you lose the rest of the list.**

---

### Problem 26 — Merge Two Sorted Lists (Easy) ✅
**Leetcode:** #21 | **Time:** O(n+m) | **Space:** O(1)

**Pattern:** Dummy node + curr pointer

**Trigger words:** "merge sorted lists", "combine two lists"

```cpp
ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
    ListNode dummy(0);
    ListNode* curr = &dummy;

    while(list1 && list2) {
        if(list1->val <= list2->val) {
            curr->next = list1;
            list1 = list1->next;
        } else {
            curr->next = list2;
            list2 = list2->next;
        }
        curr = curr->next;
    }
    if(list1) curr->next = list1;  // attach remaining in one line
    if(list2) curr->next = list2;

    return dummy.next;
}
```

**Dummy node trick:**
```
Without dummy → special case for head node
With dummy    → head is just dummy.next, no special cases
ListNode dummy(0) → stack allocated, no new/delete needed
```

---

### Problem 27 — Reorder List (Medium) ✅
**Leetcode:** #143 | **Time:** O(n) | **Space:** O(1)

**Pattern:** 3 steps — find middle + reverse + merge alternately

**Trigger words:** "reorder list", "interleave first and last"

**Key insight:** Break into 3 subproblems you already know.

```cpp
void reorderList(ListNode* head) {
    // Step 1: Find middle
    ListNode *slow = head, *fast = head;
    while(fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // Step 2: Reverse second half
    ListNode *curr = slow->next, *prev = nullptr;
    slow->next = nullptr;          // cut list at middle
    while(curr) {
        ListNode* nex = curr->next;
        curr->next = prev;
        prev = curr;
        curr = nex;
    }

    // Step 3: Merge alternately
    ListNode *first = head, *second = prev;
    while(second) {
        ListNode *tmp1 = first->next;
        ListNode *tmp2 = second->next;
        first->next = second;
        second->next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

**3 step pattern:**
```
1. slow/fast → find middle
2. cut at slow->next = nullptr → reverse second half
3. weave two halves with 2 temp pointers
```

---

### Problem 28 — Linked List Cycle (Easy) ✅
**Leetcode:** #141 | **Time:** O(n) | **Space:** O(1)

**Pattern:** Slow/fast pointers — Floyd's Cycle Detection

**Trigger words:** "linked list cycle", "detect cycle", "loop in list"

**Key insight:**
No cycle → fast hits NULL → return false.
Cycle exists → fast laps slow → they meet → return true.
Like two runners on circular track — faster one always laps slower one.

```cpp
bool hasCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while(fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if(slow == fast) return true;
    }
    return false;
}
```

---

## LINKED LISTS — PATTERN SUMMARY

```
Reverse a list                → three pointers (prev, curr, nex)
Build/merge lists             → dummy node + curr pointer
Find middle of list           → slow/fast pointers
Detect cycle                  → slow/fast pointers (Floyd's)
Reorder/rearrange             → find middle + reverse + merge
```

**Slow/Fast pointer uses:**
```
Find middle          → when fast hits end, slow is at middle
Detect cycle         → if they meet, cycle exists
Find cycle start     → additional step after detection (Floyd's full algorithm)
```

**Key rules:**
```
Always save next before overwriting:  ListNode* nex = curr->next
Always cut list before reversing:     slow->next = nullptr
Dummy node for construction:          ListNode dummy(0); return dummy.next;
```


## ══════════════════════════════════
## TOPIC 7: TREES
## ══════════════════════════════════

---

### Core Tree Concepts

```cpp
// TreeNode structure
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Traversal orders
Inorder:   Left → Root → Right  (sorted order for BST)
Preorder:  Root → Left → Right  (copying trees)
Postorder: Left → Right → Root  (deletion)
```

### Universal Tree Recursion Skeleton

```cpp
ReturnType solve(TreeNode* root) {
    if(root == nullptr) return baseValue;  // base case

    auto left  = solve(root->left);        // trust left result
    auto right = solve(root->right);       // trust right result

    // combine left, right, root->val
    return answer;
}
```

**3-part recursive thinking:**
```
1. Base case   → when do I stop?
2. Recursive   → trust it works on smaller input, STORE the return value
3. Combine     → what do I do with left and right results?
```

**⚠️ Most common mistake:**
```cpp
maxDepth(root->left);          // ❌ result thrown away
int left = maxDepth(root->left); // ✅ result stored and used
```

---

### Two-Tree Null Case Template

Use this whenever comparing two trees:
```cpp
if(p==nullptr && q==nullptr) return true;   // both null → same
if(p==nullptr || q==nullptr) return false;  // one null → different
```

---

### Problem 29 — Invert Binary Tree (Easy) ✅
**Leetcode:** #226 | **Time:** O(n) | **Space:** O(h)*

**Pattern:** Tree recursion — swap left and right at every node

**Trigger words:** "invert tree", "mirror tree"

```cpp
TreeNode* invertTree(TreeNode* root) {
    if(root == nullptr) return nullptr;
    invertTree(root->left);
    invertTree(root->right);
    swap(root->left, root->right);
    return root;
}
```

**Key:** Swap the NODES not the values → `swap(root->left, root->right)` not `swap(root->left->val, root->right->val)`

*O(h) space for recursion stack, h = height of tree.

---

### Problem 30 — Maximum Depth of Binary Tree (Easy) ✅
**Leetcode:** #104 | **Time:** O(n) | **Space:** O(h)

**Pattern:** Tree recursion — 1 + max(left depth, right depth)

**Trigger words:** "maximum depth", "height of tree", "longest path from root"

```cpp
int maxDepth(TreeNode* root) {
    if(root == nullptr) return 0;
    int left  = maxDepth(root->left);
    int right = maxDepth(root->right);
    return 1 + max(left, right);
}
```

**Why `1 + max(left, right)`:**
+1 counts current node. max picks deeper subtree.

---

### Problem 31 — Same Tree (Easy) ✅
**Leetcode:** #100 | **Time:** O(n) | **Space:** O(h)

**Pattern:** Two-tree recursion — check structure and values simultaneously

**Trigger words:** "same tree", "identical trees", "structurally identical"

```cpp
bool isSameTree(TreeNode* p, TreeNode* q) {
    if(p==nullptr && q==nullptr) return true;   // both null → same
    if(p==nullptr || q==nullptr) return false;  // one null → different
    if(p->val != q->val) return false;          // different values
    return isSameTree(p->left, q->left) && isSameTree(p->right, q->right);
}
```

---

### Problem 32 — Subtree of Another Tree (Medium) ✅
**Leetcode:** #572 | **Time:** O(n*m) | **Space:** O(h)

**Pattern:** Tree traversal + reuse isSameTree at every node

**Trigger words:** "subtree", "tree within tree", "contains subtree"

**Key insight:**
For every node in root, check if isSameTree(node, subRoot).
Reuse Problem 31 solution directly — don't reinvent it.

```cpp
bool isSubtree(TreeNode* root, TreeNode* subRoot) {
    if(root == nullptr) return false;
    if(isSame(root, subRoot)) return true;
    return isSubtree(root->left, subRoot) || isSubtree(root->right, subRoot);
}

bool isSame(TreeNode* p, TreeNode* q) {
    if(p==nullptr && q==nullptr) return true;
    if(p==nullptr || q==nullptr) return false;
    if(p->val != q->val) return false;
    return isSame(p->left, q->left) && isSame(p->right, q->right);
}
```

**The compounding lesson:**
Every solution becomes a building block.
isSameTree → directly reused in isSubtree.
As you solve more problems, you build a library of reusable functions.

---

## TREES — PATTERN SUMMARY (so far)

```
Invert/mirror tree              → swap left and right at every node
Height/depth of tree            → 1 + max(left, right)
Compare two trees               → two-tree null check + value check
Find subtree                    → traverse root + isSameTree at each node
```
