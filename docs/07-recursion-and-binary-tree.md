# 7. Recursion & Binary Tree (DFS)

> **คาถา: "ถามลูกซ้าย ถามลูกขวา แล้วรวมคำตอบ"**

## ภาพในหัว: ผู้จัดการส่งงานต่อ

```text
            [หัวหน้า]           "ขอความลึกของทีมผม"
            /        \
      [ลูกน้องซ้าย]  [ลูกน้องขวา]   แต่ละคน "ถามลูกน้องตัวเอง" ต่อ
          ...          ...
       [ไม่มีใคร]                   ← Base Case: ตอบทันทีโดยไม่ต้องถามต่อ
```

**อย่าพยายามไล่ทั้งต้นในหัว** ให้ **เชื่อ** ว่าลูกตอบถูก (leap of faith) แล้วคิดแค่ 2 อย่าง:

1. **Base Case**: node เป็น `None` แล้วตอบอะไร?
2. **Combine**: ได้คำตอบจากลูกซ้ายและขวาแล้ว รวมเป็นคำตอบของตัวเองยังไง?

## Template

```python
def solve(node):
    if node is None:            # 1. Base case
        return BASE
    left = solve(node.left)     # 2. เชื่อว่าลูกตอบถูก
    right = solve(node.right)
    return combine(node, left, right)   # 3. รวม
```

| โจทย์ | Base (`None`) | Combine |
|---|---|---|
| 0104 Max Depth | `0` | `1 + max(left, right)` |
| 0094 Inorder | `[]` | `left + [node.val] + right` |
| 0100 Same Tree | (ดูด้านล่าง: เทียบ 2 node) | `same(p.left,q.left) and same(p.right,q.right)` |
| 0101 Symmetric | (เทียบ 2 node) | `mirror(p.left,q.right) and mirror(p.right,q.left)` |

---

## 0104 Max Depth: คำนวณจากล่างขึ้นบน (Bottom-up)

```text
        3            depth(3)  = 1 + max(1, 2) = 3
       / \
      9   20         depth(9)  = 1 + max(0, 0) = 1
         /  \        depth(20) = 1 + max(1, 1) = 2
        15   7       depth(15) = depth(7) = 1
                     depth(None) = 0  ← base
```

```python
def maxDepth(root):
    if root is None:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))   # +1 ครั้งเดียว
```

## 0094 Inorder: ซ้าย → ตัวเอง → ขวา

```text
        4
       / \          Inorder  (L, Root, R): 1 2 3 4 6   ← BST จะได้ลำดับเรียงเสมอ!
      2   6         Preorder (Root, L, R): 4 2 1 3 6
     / \            Postorder(L, R, Root): 1 3 2 6 4
    1   3
```

จำง่าย: **ชื่อบอกว่า "Root" อยู่ตรงไหน** (pre = ก่อน, in = กลาง, post = หลัง)

## 0100 / 0101: Recursion บน "คู่ node"

ลำดับ base case **สำคัญมาก** (ต้องเช็ก None ก่อนแตะ `.val`):

```python
def compare(p, q):
    if p is None and q is None: return True    # ว่างทั้งคู่ = เหมือน
    if p is None or q is None:  return False   # ว่างข้างเดียว = ต่าง
    if p.val != q.val:          return False   # ค่าต่าง
    return compare(...) and compare(...)       # short-circuit: ซ้ายผิดก็ไม่ต้องดูขวา
```

### Same vs Symmetric: ต่างกันแค่ "จับคู่ใคร"

```text
Same Tree (เทียบตรงกัน)        Symmetric (เทียบแบบกระจก)
   p        q                        1
  / \      / \                    /     \
 a   b    a'  b'                 2   |   2
                                / \  |  / \
 a↔a'   b↔b'                   3   4 | 4   3
                                 กระจก
                          นอก↔นอก: p.left ↔ q.right  (3↔3)
                          ใน↔ใน:   p.right ↔ q.left  (4↔4)
```

---

## สัญญาณ

- โจทย์ให้ `root` ของ TreeNode → **เกือบทุกครั้งเริ่มจาก recursion**
- คำตอบของ node ขึ้นกับคำตอบของลูก (depth, sum, height, เหมือน/ไม่เหมือน)

## Complexity

- Time O(n): ไปทุก node ครั้งเดียว
- Space O(h): call stack ลึกเท่าความสูง (สมดุล = log n, เบี้ยวเป็นเส้น = n)
- ระวัง cost ที่ซ่อนอยู่: `left + [val] + right` ใน 0094 สร้าง list ใหม่ทุกครั้ง → ไม่ใช่ O(n) จริง
  (แก้ได้โดยส่ง `result` list เดียวเข้าไป แล้ว `append`)

## กับดักที่เคยพลาด

- **0100**: ลำดับ base case ผิด → แตะ `.val` ของ `None`
- **0101**: เทียบ "ตรงกัน" แทน "กระจก" → **นิยามความสัมพันธ์ของ subproblem ก่อนเขียน**
- **0104**: `+1` ในทั้งสองกิ่ง → ให้ `+1` ครั้งเดียวหลัง `max`
- **0094**: เดินไปลูกตรง ๆ แล้ว **ลืมทางกลับไปพ่อ** → นี่คือเหตุผลที่ต้องมี Stack (call stack หรือ explicit)

## ฝึกต่อ: Inorder แบบ Iterative (ใช้ Stack เอง)

<details>
<summary>Hint (ภาพ)</summary>

```text
1. ไหลลงซ้ายสุด ระหว่างทาง push ทุก node ใส่ stack ("จดทางกลับ")
2. ซ้ายสุดแล้ว → pop ออกมา → บันทึกค่า (นี่คือ "ตัวเอง")
3. ไปทางขวาของ node นั้น แล้วกลับไปข้อ 1
หยุดเมื่อ node เป็น None และ stack ว่าง
```
</details>

## ทวนความจำ

<details>
<summary>Q1: ทำไม max depth ของ None = 0 ไม่ใช่ 1?</summary>

ความลึกนับจำนวน node บนเส้นทาง ไม่มี node ก็คือ 0 แล้ว leaf จะได้ 1 + max(0,0) = 1 ซึ่งถูก
</details>

<details>
<summary>Q2: Inorder ของ BST มีคุณสมบัติพิเศษอะไร?</summary>

ได้ค่าที่เรียงจากน้อยไปมาก (ซ้าย < root < ขวา)
</details>

<details>
<summary>Q3: Symmetric เทียบคู่ไหนบ้าง?</summary>

นอกกับนอก `(p.left, q.right)` และในกับใน `(p.right, q.left)`
</details>
