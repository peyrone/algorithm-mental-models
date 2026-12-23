# 10. String Scanning (Array & String)

> **คาถา: "ตัดคำนำหน้าให้สั้นลงเรื่อย ๆ / เลื่อนจุดเริ่มทีละช่อง"**

เรื่องหลักของ pattern นี้คือ **Index Management และ Boundary Conditions**

---

## A. 0014 Longest Common Prefix: Horizontal Scanning

### ภาพในหัว: ไม้บรรทัดที่หดลงเรื่อย ๆ

```text
ใช้คำแรกเป็นไม้บรรทัด แล้วเอาไปทาบกับทีละคำ
ส่วนที่ไม่ตรงให้ "ตัดทิ้ง" ไม้บรรทัดจะสั้นลงเรื่อย ๆ และไม่ยาวขึ้นอีก

  ไม้บรรทัด: f l o w e r
  ทาบ "flow":  f l o w | ✂     → prefix = "flow"  (ตัดตามความยาวคำ)
  ทาบ "flight": f l | ✂         → prefix = "fl"    (ตัดตรงจุดที่ไม่ตรง)
  ไม้บรรทัดสั้นเหลือ 0 เมื่อไร → return "" ได้ทันที
```

**Invariant: prefix มีแต่สั้นลง ไม่มีทางยาวขึ้น**

```python
prefix_len = len(strs[0])
for word in strs[1:]:
    prefix_len = min(prefix_len, len(word))     # อย่าเทียบเกินความยาวคำ
    j = 0
    while j < prefix_len and strs[0][j] == word[j]:
        j += 1
    prefix_len = j                              # หยุดที่จุดไม่ตรงจุดแรก
    if prefix_len == 0:
        return ""
return strs[0][:prefix_len]
```

---

## B. 0028 Find First Occurrence: Sliding Start (Brute Force)

### ภาพในหัว: เลื่อนแผ่นใสทาบทีละช่อง

```text
haystack:  s a d b u t s a d
needle:    s a d                start=0 ✓ ตรงครบ → return 0

haystack:  l e e t c o d e
needle:    l e e t o            start=0: l e e t ✓, c≠o ✗
           . l e e t o          start=1: e≠l ✗
           . . l e e t o        start=2: ...
           ... ไม่เจอเลย → -1
```

**ไม่ต้องมี start_index แยก** (Next Step ของ 0028): ลองคิดเองก่อน

<details>
<summary>Hint</summary>

ตำแหน่งเริ่ม = `i - j` (ตัวชี้ haystack ลบด้วยจำนวนตัวที่ตรงแล้ว)
</details>

<details>
<summary>อีกวิธี: เขียนแบบ 2 ชั้นที่อ่านง่ายกว่า</summary>

```python
n, m = len(haystack), len(needle)
for start in range(n - m + 1):          # จุดเริ่มสุดท้ายที่ยังมีที่พอ
    j = 0
    while j < m and haystack[start + j] == needle[j]:
        j += 1
    if j == m:
        return start
return -1
```
</details>

`range(n - m + 1)`: ถ้า start เกินนี้ needle จะยื่นออกนอก haystack

Time O(n × m) (ยังมีวิธีที่เร็วกว่า เช่น KMP แต่ยังไม่จำเป็นตอนนี้)

---

## สัญญาณ

- เทียบ string ทีละตัวอักษร
- หา prefix / substring
- ต้องจัดการ index สองตัว (`i` ใน string หนึ่ง, `j` ในอีก string)

## กับดักที่เคยพลาด

- **0014**: ไล่ต่อหลังเจอตัวไม่ตรง และ index เกินความยาวคำ → ใช้ `min(...)` และหยุดที่จุดไม่ตรงจุดแรก
- **0028**: มี `start_index` เกินมา → คำนวณจาก `i - j` ได้
- กฎเหล็ก: **เช็ก index ก่อนอ่านค่า** (`j < m and s[j] == ...` ลำดับนี้เท่านั้น)

## ทวนความจำ

<details>
<summary>Q1: ทำไม prefix ใน 0014 ไม่มีวันยาวขึ้น?</summary>

prefix ร่วมของ k+1 คำ ยาวไม่เกิน prefix ร่วมของ k คำแรก การเพิ่มคำทำได้แค่ทำให้เงื่อนไขเข้มขึ้น
</details>

<details>
<summary>Q2: ใน 0028 ถ้า needle ยาวกว่า haystack range(n - m + 1) ให้อะไร?</summary>

`range` ของค่าติดลบหรือศูนย์ → ไม่วนเลย → return -1 เอง ไม่ต้องเขียนกรณีพิเศษ
</details>
