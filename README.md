# Gas Station Problem Visualization

**Input**

```text
gas  = [1, 2, 3, 4, 5]
cost = [3, 4, 5, 1, 2]
```

---

## Circular Layout

```text
                    (0)
                Gas = 1
               Cost = 3
               Net = -2
                   ▲
                   │
        ┌──────────┴──────────┐
        │                     │
   (4)  │                     │  (1)
 Gas=5  │                     │ Gas=2
 Cost=2 │                     │ Cost=4
 Net=+3 │                     │ Net=-2
        │                     │
        └──────────┬──────────┘
                   │
                   ▼
               (3)────────────(2)
            Gas = 4         Gas = 3
            Cost = 1        Cost = 5
            Net = +3        Net = -2
```

---

## Gas, Cost, and Net Gain

| Station | Gas | Cost | Net Gain (`gas - cost`) |
|:------:|:---:|:----:|:-----------------------:|
| 0 | 1 | 3 | -2 |
| 1 | 2 | 4 | -2 |
| 2 | 3 | 5 | -2 |
| 3 | 4 | 1 | +3 |
| 4 | 5 | 2 | +3 |

---

## Attempt 1: Start at Station 0

```text
Tank = 0

Station 0
+1 gas  -> Tank = 1
-3 cost -> Tank = -2 ❌

Cannot proceed.
```

---

## Attempt 2: Start at Station 1

```text
Tank = 0

Station 1
+2 gas  -> Tank = 2
-4 cost -> Tank = -2 ❌

Cannot proceed.
```

---

## Attempt 3: Start at Station 2

```text
Tank = 0

Station 2
+3 gas  -> Tank = 3
-5 cost -> Tank = -2 ❌

Cannot proceed.
```

---

## Attempt 4: Start at Station 3 ✅

```text
Initial Tank = 0

Station 3
+4 gas
-1 cost
Tank = 3

      ↓

Station 4
+5 gas
-2 cost
Tank = 6

      ↓

Station 0
+1 gas
-3 cost
Tank = 4

      ↓

Station 1
+2 gas
-4 cost
Tank = 2

      ↓

Station 2
+3 gas
-5 cost
Tank = 0

Completed the circuit ✅
```

---

## Tank Progression

```text
Start at Station 3

Tank
0
│
├── Station 3 : +3 → 3
├── Station 4 : +3 → 6
├── Station 0 : -2 → 4
├── Station 1 : -2 → 2
└── Station 2 : -2 → 0 ✓
```

---

## Why the Greedy Algorithm Works

### Step 1

Start at station **0**.

```text
Tank = 0

0: Tank += (1 - 3) = -2
```

Since the tank becomes negative, we cannot reach station **1**.

```
❌ Station 0 cannot be the answer.
```

---

### Step 2

Could station **1** still be the answer?

No.

To reach station **1**, we would have had to come from station **0**, but we already failed before reaching it.

So we skip station **1** as well.

---

### General Rule

Whenever the running tank becomes negative at station `i`:

```text
tank < 0
```

None of the stations between the current start and `i` can be the answer.

```text
start = i + 1
tank = 0
```

This is why we can safely skip multiple stations instead of checking every possible starting point.

---

## Final Answer

```text
Starting Station = 3
```

The car successfully completes the entire circuit without the tank ever becoming negative.
