# 5. Stack

> **คาถา: "จานซ้อน: เข้าทีหลัง ออกก่อน (LIFO)"**

## ภาพในหัว

```text
วางจานซ้อนกัน หยิบได้แค่ใบบนสุด

   ┌─────┐  ← top (ใบล่าสุด) หยิบอันนี้ก่อน
   │  [  │
   ├─────┤
   │  (  │
   ├─────┤
   │  {  │
   └─────┘
```

วงเล็บที่ **เปิดล่าสุด** ต้อง **ถูกปิดก่อน** ซึ่งตรงกับ Stack พอดี

## Invariant

**Stack มีแต่วงเล็บเปิดที่ยังไม่ถูกปิด**

## เดินทีละก้าว (0020 Valid Parentheses)

```text
pairs = { ')':'(', '}':'{', ']':'[' }    ← Hash Map: ตัวปิด → ตัวเปิดคู่ของมัน

"{[]}"
  {  เปิด → push            stack: {
  [  เปิด → push            stack: { [
  ]  ปิด, top=[ ตรงคู่ → pop  stack: {
  }  ปิด, top={ ตรงคู่ → pop  stack: (ว่าง)
  จบ + stack ว่าง → True ✓

"([)]"
  (  push                   stack: (
  [  push                   stack: ( [
  )  ปิด, top=[ ไม่ใช่ ( → False ✗ (จบเลย)

"(("
  ( ( push ทั้งคู่           stack: ( (
  จบแต่ stack ไม่ว่าง → False ✗

")"
  ปิด แต่ stack ว่าง → False ✗
```

## Template

```python
stack = []
pairs = {')': '(', '}': '{', ']': '['}
for ch in s:
    if ch in '({[':
        stack.append(ch)
    elif stack and stack[-1] == pairs[ch]:   # เช็ก "stack ไม่ว่าง" ก่อนเสมอ
        stack.pop()
    else:
        return False                          # ผิดเมื่อไรจบทันที
return len(stack) == 0                        # ต้องไม่มีตัวเปิดค้าง
```

## 3 วิธีที่วงเล็บจะผิด (จำให้ครบ)

| กรณี | ตัวอย่าง | ดักตรงไหน |
|---|---|---|
| ปิดผิดประเภท | `(]` | `stack[-1] != pairs[ch]` |
| ปิดตอนไม่มีตัวเปิด | `)` | `stack` ว่าง |
| เปิดค้าง | `((` | `len(stack) != 0` ตอนจบ |

## Stack อีกที่หนึ่ง: Call Stack ของ Recursion

ตอนเรียก recursion (0094) Python ใช้ Stack ภายในเก็บ "ยังทำไม่เสร็จ รอกลับมาทำต่อ"
→ ถ้าเขียน DFS แบบ iterative ก็ใช้ Stack เองแทน (ดู [Recursion & Binary Tree](./07-recursion-and-binary-tree.md))

## สัญญาณ

- จับคู่ **เปิด-ปิด**, ซ้อนกันได้ (nested)
- ต้องย้อนกลับไปหา "ตัวล่าสุดที่ยังค้าง"
- undo / ย้อนกลับ

## กับดักที่เคยพลาด

- **0020**: control flow ผิด และลืมเช็ก stack ว่างก่อน `stack[-1]`
- ใช้ short-circuit: `stack and ...` ถ้า stack ว่าง จะไม่ประเมินส่วนหลัง จึงไม่ error

## ทวนความจำ

<details>
<summary>Q1: ทำไม Hash Map เก็บ "ตัวปิด → ตัวเปิด" ไม่ใช่กลับกัน?</summary>

เพราะเราใช้มันตอน "เจอตัวปิด" แล้วต้องการรู้ว่าควรเจอตัวเปิดอะไรบน top
</details>

<details>
<summary>Q2: ถ้าลืมบรรทัด return len(stack) == 0 จะพังกับ input ไหน?</summary>

`"(("` หรือ `"("` → ไม่มีตัวปิดเลย loop ไม่ return False แต่ยังมีตัวเปิดค้าง
</details>
