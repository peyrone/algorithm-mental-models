# 6. Linked List

> **คาถา: "ขยับนิ้ว ≠ ตัดเชือก"**

## ภาพในหัว

Linked List = กล่องที่ผูกเชือกต่อกัน เราถือ "นิ้ว" (pointer) ชี้กล่องหนึ่งอยู่

```text
 head
  ↓
 [1]──►[1]──►[2]──►[3]──► None
  ↑
 curr (นิ้ว)
```

มี 2 การกระทำที่ **ต่างกันมาก**:

| การกระทำ | โค้ด | ภาพ | ผลต่อ list |
|---|---|---|---|
| **ขยับนิ้ว** (pointer reassignment) | `curr = curr.next` | นิ้วเลื่อนไปกล่องถัดไป | list **ไม่เปลี่ยน** |
| **ตัดเชือกผูกใหม่** (reference modification) | `curr.next = curr.next.next` | เชือกข้ามกล่องหนึ่งไป | list **เปลี่ยน** |

## ตัวอย่าง 1: 0083 Remove Duplicates (ตัดเชือก)

```text
[1]──►[1]──►[1]──►[2]
 curr

1 == 1 → ตัดเชือก (นิ้วอยู่ที่เดิม!)
[1]──────►[1]──►[2]
 curr

1 == 1 → ตัดเชือกอีก (นิ้วยังอยู่ที่เดิม)
[1]─────────────►[2]
 curr

1 != 2 → ขยับนิ้ว
[1]──►[2]
       curr     curr.next = None → จบ
```

**ทำไมนิ้วต้องอยู่ที่เดิมหลังตัด?** เพราะกล่องใหม่ที่ต่อเข้ามาอาจซ้ำอีก (ตัวซ้ำติดกันหลายตัว)

```python
curr = head
while curr and curr.next:
    if curr.val == curr.next.val:
        curr.next = curr.next.next   # ตัดเชือก (ไม่ขยับนิ้ว)
    else:
        curr = curr.next             # ขยับนิ้ว
return head
```

## ตัวอย่าง 2: 0021 Merge Two Sorted Lists (Dummy Node)

**Dummy Node** = "ตะขอ" ปลอมไว้แขวนหัว list ใหม่ จะได้ไม่ต้องเขียนกรณีพิเศษว่า "หัวคือใคร"

```text
dummy ─► ?
 tail

list1: 1 ─► 4
list2: 2 ─► 3

1 vs 2 → แขวน 1   dummy─►1
2 vs 4 → แขวน 2   dummy─►1─►2
3 vs 4 → แขวน 3   dummy─►1─►2─►3
list2 หมด → แขวน list1 ที่เหลือทั้งก้อน  dummy─►1─►2─►3─►4

return dummy.next   (ข้ามตะขอปลอม)
```

```python
dummy = ListNode()
tail = dummy
while l1 and l2:
    if l1.val <= l2.val:
        tail.next = l1; l1 = l1.next
    else:
        tail.next = l2; l2 = l2.next
    tail = tail.next
tail.next = l1 or l2       # ที่เหลือเรียงอยู่แล้ว แขวนทั้งก้อนได้เลย
return dummy.next
```

ไม่สร้าง node ใหม่ แค่ **ผูกเชือกกล่องเดิมใหม่** → O(1) extra space

## สัญญาณ

- โจทย์ให้ `head` ของ ListNode
- ต้องลบ/แทรก/รวม node
- หัว list อาจเปลี่ยน → ใช้ Dummy Node

## กับดักที่เคยพลาด

- **0083**: ขยับนิ้วแทนที่จะตัดเชือก → list ไม่เปลี่ยนเลย
- เช็ก `curr.next` ก่อนอ่าน `curr.next.val` เสมอ (`while curr and curr.next`)
- return `head` (หรือ `dummy.next`) ไม่ใช่ `curr` เพราะ `curr` เดินไปท้ายแล้ว

## ทวนความจำ

<details>
<summary>Q1: 0083 ถ้าขยับ curr ทุกครั้งหลังตัดเชือก จะพังกับ input ไหน?</summary>

`1→1→1` → ตัดครั้งแรกได้ `1→1` แล้วนิ้วขยับไปตัวที่สอง จะไม่ได้เทียบกับตัวที่สามอีก ผลคือ `1→1`
</details>

<details>
<summary>Q2: 0021 ทำไมไม่ต้องวน loop ต่อตอนลิสต์หนึ่งหมด?</summary>

ลิสต์ที่เหลือเรียงอยู่แล้ว และทุกตัวมากกว่าหรือเท่ากับตัวสุดท้ายที่แขวนไป จึงแขวนทั้งก้อนได้เลย
</details>
