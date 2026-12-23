# 8. Divide & Conquer

> **คาถา: "ผ่าครึ่ง ทำทั้งสองฝั่ง แล้วประกอบ"**

## ภาพในหัว: ยกของขึ้นตาชั่งให้สมดุล

```text
แขวนตาชั่งจาก "จุดกึ่งกลาง" ของแถวที่เรียงแล้ว
ซ้ายกับขวาจะหนักพอ ๆ กัน (สมดุล)

[-10, -3, 0, 5, 9]
           ↑
          mid → root
   ┌───────┴───────┐
[-10, -3]        [5, 9]
     ↑               ↑
   mid → ลูกซ้าย     mid → ลูกขวา
```

## Divide & Conquer vs Binary Search (เคยสับสน!)

| | Binary Search | Divide & Conquer |
|---|---|---|
| ผ่าครึ่งแล้ว | **ทิ้ง** ครึ่งหนึ่ง | **ทำทั้งสอง** ครึ่ง |
| ภาพ | เดินทางแยก เลือกทางเดียว | แบ่งงานให้ 2 ทีม |
| Time | O(log n) | O(n) ในโจทย์นี้ (ทุกตัวต้องได้เป็น node) |

## 3 ขั้น

1. **Divide**: เลือก `mid` เป็น root
2. **Conquer**: สร้าง subtree ซ้ายจากครึ่งซ้าย และขวาจากครึ่งขวา (recursion)
3. **Combine**: ผูก `root.left`, `root.right` แล้ว return root

## เดินทีละก้าว (0108 Sorted Array → BST)

```text
build([-10,-3,0,5,9])  mid=2 → 0
├─ build([-10,-3])     mid=1 → -3
│  ├─ build([-10])     mid=0 → -10
│  └─ build([])        → None
└─ build([5,9])        mid=1 → 9
   ├─ build([5])       mid=0 → 5
   └─ build([])        → None

ผลลัพธ์:
         0
        / \
      -3   9
      /   /
   -10   5
```

**ทำไมถูก?** ทุกตัวซ้ายของ mid < mid < ทุกตัวขวา → เป็น BST
**ทำไมสมดุล?** ใช้ตรงกลาง → สองฝั่งต่างกันไม่เกิน 1 ตัว

## Template (แบบ slicing: อ่านง่าย)

```python
def build(nums):
    if not nums:
        return None
    mid = len(nums) // 2
    root = TreeNode(nums[mid])
    root.left = build(nums[:mid])
    root.right = build(nums[mid + 1:])
    return root
```

**Cost ที่ซ่อนอยู่:** `nums[:mid]` copy array ใหม่ทุกครั้ง → รวมแล้ว O(n log n) ไม่ใช่ O(n)

## ฝึกต่อ: ใช้ index แทน slicing

<details>
<summary>Hint</summary>

ส่ง `(lo, hi)` แทน array ใหม่ ใช้ช่วงครึ่งเปิด `[lo, hi)` แบบเดียวกับ Binary Search
- base case: `lo == hi` → None
- `mid = (lo + hi) // 2`
- ซ้าย: `[lo, mid)` / ขวา: `[mid + 1, hi)`
</details>

## สัญญาณ

- "**height-balanced**", "สร้าง tree จาก array เรียงแล้ว"
- ปัญหาใหญ่แบ่งเป็นปัญหาเล็ก **ที่หน้าตาเหมือนเดิม** และต้องใช้ **ทุก** ส่วน
- (อนาคต) Merge Sort, Quick Sort ใช้ pattern นี้

## กับดักที่เคยพลาด

- **0108**: ใช้ logic ของ Binary Search → ทิ้งข้อมูลครึ่งหนึ่ง ทำให้ node หาย
- ต้องตัด `mid` ออกจากทั้งสองฝั่ง (`[:mid]`, `[mid+1:]`) ไม่อย่างนั้นวนไม่จบ

## ทวนความจำ

<details>
<summary>Q1: ต่างจาก Binary Search ตรงไหนในประโยคเดียว?</summary>

Binary Search ทิ้งครึ่งหนึ่ง ส่วน Divide & Conquer ทำทั้งสองครึ่งแล้วประกอบกลับ
</details>

<details>
<summary>Q2: ถ้าเลือก nums[0] เป็น root แทน mid จะเกิดอะไร?</summary>

ยังเป็น BST แต่เบี้ยวเป็นเส้นตรงไปทางขวา (ไม่ balanced) สูง n
</details>
