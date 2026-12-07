# ANTWORKS — คู่มือเชิงเทคนิคและคณิตศาสตร์เบื้องหลังเกม

[English version](TECHNICAL_GUIDE_EN.md) · [เล่น ANTWORKS](https://pokpongg.github.io/antworks/) · [Source code](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html)

**เวอร์ชัน:** V5.3 — Audio Recovery  
**Source baseline:** commit d235eacbd47db42d9f6a39e9baded03ebb478393

เอกสารนี้อธิบายสถาปัตยกรรม โครงสร้างข้อมูล Algorithm คณิตศาสตร์ การจำลอง การวาดภาพ การสร้างเพลง การทดสอบ และแนวทางต่อยอด อ้างอิงโค้ดจริง ณ commit ข้างต้น สมการหลักแสดงเป็นภาพ SVG ใน repository เพื่อให้อ่านบนมือถือได้สะดวก ส่วน LaTeX ต้นฉบับดูได้ที่ [Formula reference](docs/equations/FORMULAS.md)

## สารบัญ

1. สถาปัตยกรรมและการทำงาน
2. Voxel และการแปลงดัชนี
3. State transition และกฎอนุรักษ์
4. Procedural level generation
5. Visibility และ DDA ray traversal
6. แรงโน้มถ่วงและ Array Compaction
7. Puzzle generator และความสามารถในการชนะ
8. Input การจัดตาราง และเงื่อนไขจบเกม
9. Game loop และเวลาเชิงตัวเลข
10. Projection และ Rendering
11. Animation และ Interpolation
12. การสังเคราะห์เสียงและ Mobile Audio Recovery
13. UI การบันทึกข้อมูล และ Undo
14. Computational Complexity
15. การทดสอบและ Debugging
16. แนวทางวิจัยและ Refactoring
17. แผนที่อ่านโค้ดและแบบฝึกหัด

## 1. สถาปัตยกรรมและการทำงาน

ANTWORKS เป็นเกมปริศนาฝั่งผู้เล่น (client-side) เขียนด้วย vanilla JavaScript, HTML และ CSS ใช้ Canvas 2D วาดภาพ, Web Audio สังเคราะห์เสียง และ localStorage บันทึกความคืบหน้า ไม่ต้องมี game server, database, 3D engine ภายนอก หรือไฟล์เพลงที่ดาวน์โหลดเพิ่ม GitHub Pages ทำหน้าที่เผยแพร่ static file เท่านั้น

โค้ดทั้งหมดอยู่ใน index.html ไฟล์เดียว แต่แบ่งระบบตามหน้าที่ได้ดังนี้

| ระบบ | ฟังก์ชันหลัก | หน้าที่ |
|---|---|---|
| World model | idx, get, unpack, makeModel | เก็บและสร้างโลก voxel |
| Visibility | candidates, clearFront, sortCandidates | หาก้อนที่เก็บได้ตามกติกา |
| Puzzle design | makeQueue, init | สร้างลำดับอ้างอิงและแจกกล่องมด |
| Simulation | choose, step, applyGravity | เปลี่ยนสถานะจริง |
| Time | frame | กำหนดรอบคำนวณและวาดภาพ |
| Graphics | project, face, draw, antMotion | ฉายภาพและ animation |
| Audio | initMusic, musicFrame, musicNote, tone | สังเคราะห์เสียงและกู้คืน context |
| UI / persistence | renderUI, snapshot, undo, saveProgress, readProgress | ปุ่ม ประวัติ และการปลดล็อก |

~~~mermaid
flowchart TD
  Start[อ่านความคืบหน้าที่บันทึก] --> Init[สร้างโลกและคิวมด]
  Init --> State[สถานะจริงของเกม]
  Input[แตะหรือปัดหน้าจอ] --> State
  Loop[Animation frame] --> Rules[ตรวจด้านหน้าและกฎเก็บน้ำตาล]
  State --> Rules
  Rules --> Gravity[ลบก้อนและจัดคอลัมน์]
  Gravity --> State
  State --> Draw[วาด Canvas และอัปเดต DOM]
  Loop --> Audio[จัดตารางเสียง]
  Rules --> End[ชนะหรือเกิด deadlock]
  End --> Save[บันทึกการปลดล็อกเมื่อชนะ]
~~~

หลักสำคัญคือ **แยก Simulation ออกจาก Presentation** เกมลบน้ำตาลในเชิงตรรกะก่อนที่ภาพมดจะเดินไปถึง Animation ไม่ใช่ผู้ตัดสินว่าการเก็บนั้นถูกกติกาหรือไม่ การแยกแบบนี้ทำให้ทดสอบแบบ headless ได้ และอธิบายว่าทำไม progress bar จึงอาจเดินเร็วกว่าภาพมด

Source: [สถานะและ grid helpers](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L7-L15), [Game loop](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262).

## 2. Voxel และการแปลงดัชนี

Voxel เปรียบเสมือน Pixel ในโลกสามมิติ กำหนดกองน้ำตาลเป็น tensor ดังนี้

![Equation 1: voxel-tensor](docs/equations/01-voxel-tensor.svg)

พิกัดเริ่มที่ศูนย์ แกน x และ y อยู่ในแนวนอน ส่วน z คือความสูง ชั้นพื้นคือ z = 0 รหัสสี: -1 ช่องว่าง, 0 ดำ, 1 แดง, 2 ส้ม, 3 ฟ้า, 4 ขาว, 5 เหลือง และ 6 เขียว

แทนการสร้าง object ต่อก้อน เราใช้ signed 8-bit Typed Array แบบหนึ่งมิติ (Tensor Flattening)

~~~js
const a = new Int8Array(N * N * H);
const idx = (x, y, z) => (z * N + y) * N + x;
~~~

สมการแปลงพิกัดเป็นดัชนีและแปลงกลับ

![Equation 2: flatten-index](docs/equations/02-flatten-index.svg)

![Equation 3: inverse-index](docs/equations/03-inverse-index.svg)

ตัวอย่าง N = 5 พิกัด (2,3,1) เท่ากับ index 42 ใน Python/NumPy คิดเป็น array shape (H,N,N) เรียก grid[z,y,x] พื้นที่ข้อมูลของ Typed Array เท่ากับ N²H bytes: Level 1 ใช้ 125 bytes, Level 5 ใช้ 2,535 bytes และด่านขนาดสูงสุดใช้ 5,491 bytes ไม่รวม object overhead, คิว, ประวัติ หรือการวาดภาพ

Int8Array เริ่มต้นเป็น 0 ไม่ใช่ -1; makeModel จึงเขียนค่าทุกช่อง ถ้าสร้างโลกไม่เต็มในอนาคตต้องกำหนดช่องว่างให้เป็น -1 ด้วย get() คืน -1 เมื่ออยู่นอกขอบ จึงตรวจเพื่อนบ้านได้ง่าย ส่วนการหา index และแปลงกลับใช้เวลา O(1)

Source: [Grid](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L8-L15), [Model](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L46-L60).

## 3. State transition และกฎอนุรักษ์

มองเกมเป็นแบบจำลองเปลี่ยนสถานะ (State Transition Model) แบบย่อได้ว่า

![Equation 4: game-state](docs/equations/04-game-state.svg)

V คือโลก voxel, Q คิวสำรอง 5 แนว, A ช่องทำงาน 5 ช่อง, θ มุมกล้อง, L จำนวนก้อนที่เหลือ และ m คือ mode (play, pause, win, lose) นี่เป็น state แบบย่อ ไม่ใช่ Markov state ที่ครบถ้วนสำหรับ replay แบบเป๊ะ ๆ เพราะยังต้องมี tick, เศษ budget, timing และ input events

~~~js
{ c: 3, n: 12, id: 7 }
~~~

ตัวอย่างกล่องมดสีฟ้าเก็บได้อีก 12 ก้อน มี ID 7 ในลำดับอ้างอิง เราไม่ได้สร้าง object มดทุกตัวในคิว แต่สร้าง visual ant เมื่อเกิดการเก็บจริง

ให้ B_c(V) เป็นจำนวนก้อนสี c ที่เหลือ ส่วน R_c(Q) และ A_c(A) คือความจุการเก็บสีเดียวกันในคิวสำรองและช่องทำงาน สมการอนุรักษ์ต่อสี (Conservation Invariant) คือ

![Equation 5: color-conservation](docs/equations/05-color-conservation.svg)

เมื่อรวมทุกสีจะได้

![Equation 6: total-conservation](docs/equations/06-total-conservation.svg)

ย้ายกล่องไม่เปลี่ยนความจุ เก็บหนึ่งก้อนลดจำนวนก้อนและความจุสีเดียวกันลงหนึ่ง Gravity เปลี่ยนตำแหน่งแต่ไม่เปลี่ยนจำนวน Undo คืนค่าชุดข้อมูลเดิมที่สอดคล้องกัน สมการเหล่านี้ใช้ตรวจ regression test ได้ดี แต่เป็นเงื่อนไขจำเป็น ไม่ใช่เงื่อนไขเพียงพอที่จะพิสูจน์ว่าเกมชนะได้

Source: [Queue](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L62-L76), [Choose/Undo](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L107-L110), [Step](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244).

## 4. Procedural level generation

makeModel ใช้ deterministic pseudorandom number generator แบบผสมบิตจำนวนเต็ม 32-bit ในลักษณะ Mulberry32

~~~js
rng = seeded(6143 + level * 173);
~~~

Seed ของด่าน ℓ คือ s(ℓ) = 6143 + 173ℓ เมื่อใช้ source version เดิม restart ด่านเดิมจะได้ voxel และคิวเดิม ไม่ได้แปลว่าจะจำลอง input ผู้เล่นหรือ Math.random ของ animation เหมือนเดิม

| Level | N × N × H | จำนวนก้อน | จำนวนสี | โอกาสสุ่มกำหนดสีใหม่ |
|---|---:|---:|---:|---:|
| 1 | 5 × 5 × 5 | 125 | 3 | 0% |
| 2 | 6 × 6 × 6 | 216 | 4 | 0% |
| 3 | 8 × 8 × 8 | 512 | 5 | 9% |
| 4 | 10 × 10 × 10 | 1,000 | 6 | 9% |
| 5–7 | 13 × 13 × 15 | 2,535 | 7 | 18% |
| 8–10 | 15 × 15 × 17 | 3,825 | 7 | 18% |
| 11–100 | 17 × 17 × 19 | 5,491 | 7 | 18% |

สีพื้นฐานมีความสัมพันธ์เชิงพื้นที่ ไม่ใช่ Independent Uniform Noise ล้วน ๆ กำหนด p เป็นขนาด patch (2 ในด่าน 1–2, 3 ในด่านอื่น), K จำนวนสี, U เป็น offset จำนวนเต็มในช่วง [0,K-1] ที่สุ่มด้วย seed แล้วคำนวณดัชนี palette

![Equation 7: color-field](docs/equations/07-color-field.svg)

สีจริงคือ palette[j] ด้วยความน่าจะเป็น r ระบบสุ่มดัชนีใหม่อย่างสม่ำเสมอ ซึ่งอาจได้สีเดิมด้วย โอกาสเปลี่ยนสีจริงจึงเป็น r(1-1/K) ไม่ใช่ r

เทียบได้กับ Data Generating Process (DGP) ที่มี structured signal บวก noise: patch ใหญ่ทำให้สีใกล้กันสัมพันธ์กันมากขึ้น จำนวนสีและ noise ที่สูงขึ้นมักทำให้เก็บสีเดียวต่อเนื่องยากขึ้น แต่ความยากไม่ได้เพิ่มแบบ monotonic โดยอัตโนมัติ

Source: [PRNG](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L10), [makeModel](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L46-L60).

## 5. Visibility และ DDA ray traversal

ก้อนที่จะเก็บได้ต้องอยู่ z = 0 สีตรงกับมด หันเข้าหากล้อง และไม่มีสิ่งกีดขวางในระดับพื้น

### 5.1 Face orientation

ทิศไปหาผู้เล่นในระนาบแนวนอนคือ

![Equation 8: camera-direction](docs/equations/08-camera-direction.svg)

Normal vector ของด้านที่เป็นไปได้มีสี่ทิศ (1,0), (-1,0), (0,1), (0,-1) ด้านที่เข้ากติกาต้องผ่าน Dot Product

![Equation 9: dot-product](docs/equations/09-dot-product.svg)

ที่ θ = 45° ด้าน +x,+y หันเข้าหาผู้เล่น ที่ θ = 180° เหลือด้าน -y ตาม tolerance จากนั้น scan แต่ละแนวจากขอบด้านที่เข้ากติกาเพื่อหาช่อง occupied ตัวแรกบนพื้น

### 5.2 Occlusion ด้วย Digital Differential Analyzer

ที่มุมกล้องเฉียง การเป็นก้อนแรกตามแนวแกนยังไม่พอ clearFront() ตรวจ ray จากสามตำแหน่งบนด้านก้อน คือ 20%, 50%, 80% โดยเลื่อนจุดเริ่มออกมาด้วย epsilon ไม่ให้ชนก้อนตัวเอง

ให้ t_x และ t_y เป็นระยะพารามิเตอร์ถึงขอบช่องถัดไปตามแกน x,y หลังข้ามขอบแล้วระยะเพิ่มขึ้นตาม

![Equation 10: dda-increments](docs/equations/10-dda-increments.svg)

ถ้าองค์ประกอบใกล้ศูนย์ใช้ infinity เลือกข้ามแกนที่มี t น้อยกว่า ถ้าเท่ากันข้ามทั้งสองแกน หากพบ occupied cell ถือว่าถูกบัง ด้านนั้นผ่านเมื่อมีอย่างน้อยหนึ่ง ray ออกจากตารางได้โดยไม่ถูกบัง

~~~text
สำหรับทุกด้านที่หันเข้าหากล้อง:
    สำหรับแต่ละแนว scan:
        หาช่อง occupied ตัวแรกที่ z = 0
        ถ้า ray ตัวอย่างไปหาผู้เล่นได้:
            เพิ่มก้อนเข้า bucket ของสีเพียงครั้งเดียว
~~~

Set ป้องกันก้อนที่มุมซ้ำกัน candidates() คืน bucket 7 กลุ่ม sortCandidates() เรียงระยะห่างขอบจากน้อยไปมาก ถ้าเท่ากันใช้ flattened index; comparator ตาม z ไม่มีผลในปัจจุบันเพราะทุกเป้าหมายอยู่พื้น

**ข้อแตกต่างสำคัญ:** candidates(a,null) ตรวจทุกด้านตามแกนโดยไม่ใช้ DDA สำหรับสร้างคิวและตรวจ deadlock ส่วน candidates(a,angle) ใช้กฎมุมกล้องจริง ทั้งสองไม่ใช่ transition environment เดียวกัน

ข้อจำกัด: เป็น ground-plane occlusion ไม่ใช่ full 3D collision/visibility สาม ray เป็นการประมาณ การผ่านมุมพอดีจะข้ามช่องที่สัมผัสเพียงมุม Renderer ใช้การเรียงความลึกอีกแบบหนึ่ง จึงอาจมีกรณีภาพที่เห็นไม่ตรงกับก้อนที่เก็บได้

Source: [clearFront และ candidates](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L16-L44).

## 6. แรงโน้มถ่วงและ Array Compaction

หลังลบก้อนเป็น -1 แล้ว applyGravity() จัดแต่ละคอลัมน์ตามแกน z ให้ชิดพื้น โดยอ่านจากล่างขึ้นบนและเขียนค่าที่ไม่ว่างลงตำแหน่ง write ถัดไป รักษาลำดับเดิม

~~~text
z = 3       เขียว             ว่าง
z = 2       เหลือง            เขียว
z = 1       ฟ้า      -->     เหลือง
z = 0       ว่าง             ฟ้า
~~~

ตัวอย่างโค้ดเทียบเท่าสำหรับหนึ่งคอลัมน์:

~~~js
function compact(column) {
  let write = 0;
  for (let read = 0; read < column.length; read++) {
    if (column[read] >= 0) column[write++] = column[read];
  }
  column.fill(-1, write);
}
~~~

Stable two-pointer compaction รักษาจำนวนแต่ละสีและกำจัดช่องว่างใต้ก้อน โค้ดจริงยังบันทึก animation event ของก้อนที่เคลื่อนด้วย x,y,from,to,color,elapsed time,duration

นี่คือ Discrete Gravity ไม่ใช่ Newtonian rigid-body physics ไม่มีแรง มวล ความเร่ง การล้มด้านข้าง หรือการชนจริง สถานะตกทันที ส่วนภาพตกเป็นระบบแยก

ปัจจุบันเรียก gravity ทีหนึ่งใช้ O(N²H) เพราะ scan ทั้งโลก จริง ๆ ก่อนเรียก gravity มีการลบเพียงคอลัมน์เดียว จึงลดเป็น O(H) ได้หากปรับให้จัดเฉพาะคอลัมน์นั้น (ข้อเสนอ ยังไม่ได้แก้โค้ด)

Source: [applyGravity](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L45).

## 7. Puzzle generator และความสามารถในการชนะ

### 7.1 สร้างลำดับเฉลยอ้างอิง

การสุ่มสีและจำนวนมดอย่างอิสระจากกองน้ำตาลอาจทำให้เกมไม่มีทางชนะตั้งแต่ต้น makeQueue จึง clone โลกเริ่มต้น แล้วจำลองการเก็บจากทุกด้าน

ให้ C_c(V) เป็นเซตของก้อนสี c ที่เข้าถึงได้ Greedy Algorithm เลือก

![Equation 11: greedy-choice](docs/equations/11-greedy-choice.svg)

หากเสมอกันให้รหัสสีต่ำกว่า ด่าน 3–4 มีโอกาสเลือกอันดับสอง 15% เมื่อมีให้เลือก ด่าน 5+ ใช้ 30% ความจุกล่องเท่ากับจำนวนที่เก็บจริงก่อนชน cap หรือหมดก้อนสีที่เข้าถึงได้ cap ของด่าน 1,2,3,4,5+ คือ 18,24,36,48,60 ตามลำดับ ไม่ใช่จำนวนที่บังคับว่าต้องได้ทุกกล่อง

~~~text
copy = clone(world)
while some cubes remain:
    rank currently accessible colors
    choose highest-ranked color (sometimes second)
    count = 0
    while count < cap and that color is accessible:
        remove its first sorted candidate
        apply gravity
        count += 1
    append {color, count, sequence_id}
assert total crate capacity == initial cube count
assert reference world is empty
~~~

แจกกล่องไปยัง FIFO lane 5 แนวแบบ round-robin: packet j ไป lane j mod 5 เมื่อ j เริ่มที่ 0 เลือกได้เฉพาะหัวคิวแต่ละแนว ดังนั้น ID ต่ำสุดที่ยังไม่ถูกเลือกจะอยู่หัวคิวแนวใดแนวหนึ่งเสมอ

### 7.2 สิ่งที่รับประกันและสิ่งที่ไม่รับประกัน

สอง assertion ท้าย generator รับรองว่าลำดับอ้างอิงเก็บได้ครบ **ภายใต้กติกาทุกด้านและลำดับ candidate นั้น** ไม่ได้พิสูจน์ว่าทุกการเล่นภายใต้มุมกล้องหมุนจะชนะ ลำดับเก็บต่างกันทำให้ gravity เปิดสีถัดไปต่างกัน แม้เลือกกล่องตาม ID ก็อาจต้องใช้ช่อง active หลายช่อง

การจำลอง V5 แบบ headless พบ trajectory ที่ชนะในด่าน 1–5 โดยใช้ ordered policy ไม่ใช่การเล่นบนมือถือจริง กฎสร้างด่านและเก็บก้อน V5.3 ยังคงแนวทางเดิม ด่าน 6–100 ยังไม่ได้ตรวจครบ

แนวทางที่เข้มแข็งกว่าคือสร้าง/ตรวจด่านใน transition environment เดียวกับที่เล่นจริง หรือใช้ search algorithm สำรวจ state/action

### 7.3 Hint ยังไม่ใช่ Solver

hint() ตรวจว่ากล่อง active เก็บได้จากด้านใดหรือไม่ ถ้าได้จะให้รอหรือหมุน มิฉะนั้นแนะนำหัวคิวที่ ID ต่ำสุด เป็น reference-order heuristic ไม่ใช่การ optimize ทุก state หรือรับประกันกู้สถานการณ์ได้

Source: [makeQueue และ init](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L62-L76), [hint](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L137-L144).

## 8. Input การจัดตาราง และเงื่อนไขจบเกม

choose(i) รับคำสั่งเฉพาะ mode play และมีช่อง active ว่าง ก่อนย้ายหัวคิวจะบันทึก snapshot ช่อง active 5 ช่องคือ resource constraint กล่องที่ไม่มีสีให้เก็บจะค้างจนการเก็บอื่นเปิดสีของมัน หรือผู้เล่น Undo

step() หา candidate ตามกล้อง คัด active colony ที่มี bucket สีตรงกัน แล้วเลือกด้วย tick modulo จำนวนกล่องที่มีสิทธิ์ ณ รอบนั้น เป็น round-robin-like scheduling ไม่ใช่การรับประกัน fairness ระยะยาว

~~~js
let o = active[tick++ % active.length];
let p = o.p, i = b[p.c][0];
vox[i] = -1;
left--;
p.n--;
applyGravity(vox, drops);
if (p.n === 0) slots[o.i] = null;
~~~

ชนะเมื่อ L = 0; unlockNext บันทึกด่านถัดไปทันที สูงสุด 100 ด่าน

แพ้เมื่อ (ช่อง active เต็มทั้งหมด **หรือ** คิวสำรองหมดทั้งหมด) และไม่มี active crate ใดเก็บก้อนที่เข้าถึงได้จากทุกด้าน ไม่ใช่แพ้เพราะหมดเวลา หากสีไม่อยู่ด้านหน้าปัจจุบันแต่มีอีกด้าน เกมยังไม่ถือว่าแพ้ รอหมุนหรือหมุนเองได้

Source: [choose](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L110), [step และ show](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244-L245).

## 9. Game loop และเวลาเชิงตัวเลข

requestAnimationFrame เรียก frame(now) ก่อน browser repaint ไม่ได้ล็อก 60 FPS เกมคำนวณเวลาที่ผ่านไปในหน่วยวินาที

![Equation 12: delta-time](docs/equations/12-delta-time.svg)

เฟรมแรกตามปกติใช้ dt = 0 จำกัด dt ที่ 0.05 วินาทีเพื่อไม่ให้เกิด catch-up work มากหลังสลับแอปหรือเฟรมค้าง แลกกับการทิ้งเวลาจริงส่วนเกิน จึงไม่ใช่ wall-clock simulation

ถ้าเปิด auto-rotation และไม่ได้ drag

![Equation 13: rotation](docs/equations/13-rotation.svg)

ω = 0.55 rad/s สำหรับด่าน 1–2 และ 0.42 rad/s หลังจากนั้น หมุนครบหนึ่งรอบประมาณ 11.4 และ 15.0 วินาทีตามลำดับ ขณะ drag หยุดเก็บน้ำตาล เมื่อปัดมากพอ auto-rotation กลับหลัง 1.8 วินาที ปุ่ม speed ไม่ได้คูณ ω

ใช้ fractional accumulator จัดจำนวนรอบพยายามเก็บน้ำตาล

![Equation 14: time-budget](docs/equations/14-time-budget.svg)

![Equation 15: step-count](docs/equations/15-step-count.svg)

s คือ speed 1×,2×,4× และ ℓ คือเลขด่าน เรียก step() k ครั้ง แต่แต่ละครั้งไม่จำเป็นต้องเก็บสำเร็จ ดังนั้น 32 attempts/s ที่ Level 1 และ 42 attempts/s ตั้งแต่ Level 6 ที่ 1× ไม่ใช่ throughput ที่รับประกัน หลาย step ในเฟรมเดียวใช้มุมเดียวกัน

frame ยังอัปเดต visual timer ด้วย dt·s ลบ animation ที่จบ อัปเดต UI เมื่อ dirty และเกิน 90 ms จัดตารางเสียง แล้ววาดภาพ แนวทางปรับปรุงคือ reset accumulator ชัดเจนเมื่อ restart แยก simulation clock จาก renderer และเก็บ input พร้อมเวลาเพื่อ reproducibility

Source: [frame และ controls](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262).

## 10. Projection และ Rendering

### 10.1 Linear Algebra

Canvas มีเพียงสองมิติ เกมใช้ orthographic-style axonometric projection ที่ไม่มี perspective division

หมุนพิกัดรอบแกน z ด้วย Rotation Matrix

![Equation 16: rotation-matrix](docs/equations/16-rotation-matrix.svg)

แล้วฉายตำแหน่ง (x-N/2,y-N/2,z) ลงหน้าจอด้วย

![Equation 17: projection-matrix](docs/equations/17-projection-matrix.svg)

s เป็น scale ให้ภาพพอดี stage ส่วน b_x,b_y เป็น offset ของจุดอ้างอิง แกน y ของ Canvas เพิ่มลงล่าง จึงใช้ -0.88 กับ z เพื่อให้ก้อนที่สูงขึ้นแสดงด้านบน ค่า 0.43 และ 0.88 เป็นสัดส่วนที่ปรับเพื่อความสวย ไม่ใช่กล้องที่ calibrated ทางกายภาพ และไม่ใช่ fixed-angle isometric engine

### 10.2 Face culling และ Painter's Algorithm

สำหรับ voxel แต่ละก้อน ตรวจเพื่อนบ้านทิศ x,y ที่หันเข้ากล้องและด้านบน ถ้าไม่มีเพื่อนบ้านจึงสร้าง quadrilateral จากการ project จุดยอดสี่จุด เรียงหน้าด้วย depth key โดยประมาณ

![Equation 18: depth-key](docs/equations/18-depth-key.svg)

เพิ่ม offset เล็ก ๆ ตามประเภทหน้าเพื่อจัดลำดับ วาดจาก depth key น้อยไปมากเลียนแบบการบังกัน (Painter's Algorithm) ไม่ใช่ per-pixel z-buffer จึงอาจมี overlap ผิดในรูปทรงบางกรณี

แสงเงาใช้ตัวคูณ RGB 0.68,0.84,1.08 แล้ว clamp ที่ 255 ไม่มี dynamic lighting และจำกัด devicePixelRatio ไว้ 1.7 เพื่อลดภาระ render

Source: [resize, project, face](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L246-L249), [draw](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L255-L260).

## 11. Animation และ Interpolation

มดมี progress u = min(1,t/d) โดย d สุ่มในช่วง [1.18,1.50) วินาที simulation

| ช่วง | Animation |
|---|---|
| 0 ≤ u < 0.48 | เดินจากรังไปเป้าหมาย |
| 0.48 ≤ u < 0.64 | หยิบก้อน |
| 0.64 ≤ u ≤ 1 | แบกก้อนกลับรัง |

Linear Interpolation (LERP)

![Equation 19: lerp](docs/equations/19-lerp.svg)

ขาไปใช้ q = u/0.48 ขากลับใช้ q = (u-0.64)/0.36 เพิ่ม sinusoidal bob ให้ภาพมีชีวิต คำนวณมุมหันของมดด้วย atan2 จากความต่างตำแหน่งในช่วงเวลาสั้น ๆ และขยับขาที่ k ด้วย sine wave

![Equation 20: leg-motion](docs/equations/20-leg-motion.svg)

ตำแหน่งเป้าหมายบนจอคำนวณใหม่ตามมุมหมุน ก้อนที่ตกก็ interpolate จากความสูงเดิมไปความสูงใหม่ โค้ดจำกัด visual ant ไว้ 140 ตัว และ falling-block object 120 ตัว

นี่คือ kinematic animation ไม่ใช่ autonomous-agent simulation ไม่มี pathfinding, collision ระหว่างมด หรือการลบ voxel ณ เวลาที่มดหยิบจริง ภาพตกอาจทับกับโลกที่ถูกจัดในเชิงตรรกะไปแล้วชั่วคราว

Source: [ant, lerp, antMotion](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L251-L254), [step](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244).

## 12. การสังเคราะห์เสียงและ Mobile Audio Recovery

### 12.1 เพลงต้นฉบับจาก Web Audio

เพลงเป็นการเล่นลำดับโน้ตที่แต่งไว้ 8 ห้อง 64 ขั้น มี melody, chord, arpeggio และ bass ไม่ใช่ไฟล์บันทึกเสียง

MIDI note n แปลงเป็นความถี่ equal temperament

![Equation 21: midi-frequency](docs/equations/21-midi-frequency.svg)

เช่น n = 69 คือ A4 = 440 Hz; n = 72 คือ C5 ≈ 523.25 Hz สร้างคลื่น sine หรือ triangle และกำหนด gain envelope ตัวอย่าง sine component

![Equation 22: sound-wave](docs/equations/22-sound-wave.svg)

Envelope จริงใช้ linear attack 18 ms แล้ว exponential decay ไปยังค่าบวกเล็ก ๆ 0.0001 เพราะ exponential ramp ไม่สามารถตั้งปลายทางเป็นศูนย์ โน้ตต่อเข้ากับ music gain bus (gain ปกติ 0.13) แล้วไป destination ส่วน SFX ต่อแยกไป destination จึงเปิดปิดอิสระได้

ขั้นโน้ตห่างกัน 0.32 วินาที เพลงวนประมาณ 64×0.32 = 20.48 วินาที Scheduler มองล่วงหน้า 0.18 วินาทีโดยใช้ AudioContext.currentTime ไม่ใช่ frame count เมื่อช้าเกินจะเริ่มจัดตารางจากเวลาปัจจุบัน ไม่เล่น backlog จำนวนมหาศาล

### 12.2 ทำไมเสียงหายเมื่อออกจากเกม

เบราว์เซอร์อาจ suspend หรือ interrupt Web Audio เมื่อสลับแอป ล็อกจอ หรือออกจากหน้า บางครั้ง context รายงาน running แต่เสียงไม่ได้ยินจริง จึงต้องแยกระบบกู้คืนจาก game simulation

V5.3 ใช้แนวทาง:

1. เมื่อไป background ให้ mark ว่าอาจต้องใช้ gesture ใหม่ reset scheduling cursor และ mute music bus เมื่อ document.hidden
2. เมื่อ visibility เปลี่ยนกลับ, pageshow หรือ focus พยายาม resume context เดิม
3. เมื่อมี pointer/touch/key/click ที่ผู้ใช้ทำจริง สร้าง context ใหม่หากตัวเดิมถูก flag ว่าขัดข้อง ต้องใช้ gesture หรือ closed
4. Reset เวลาจัดตารางเสียงและคืน gain ตาม preference โดยรักษาสถานะ SFX แยกกัน
5. แยก audio exception ไม่ให้หยุด game loop และไม่เปลี่ยน preference ของผู้เล่นเพียงเพราะเกิด fault

จำกัดการ resume ที่ไม่ได้มาจาก gesture ให้ห่างอย่างน้อย 1.2 วินาที และตรวจ identity ของ context ใน async callback เพื่อไม่ให้ context เก่าเขียนทับสถานะใหม่ มีการเก็บ preference ใน localStorage

ทดสอบกับ mocked browser/audio APIs แล้ว แต่ยังต้องทดสอบอุปกรณ์ iPhone จริง ข้อกำหนด autoplay ของ browser อาจบังคับให้แตะหน้าจอ จึงไม่รับประกันว่าจะได้ยินเสียงกลับมาโดยอัตโนมัติทุกครั้ง

Source: [Audio lifecycle](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L145-L216), [Scheduler](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L217-L243).

## 13. UI การบันทึกข้อมูล และ Undo

### 13.1 DOM identity

V5.1 แก้บั๊กที่ reserve DOM ถูกสร้างใหม่ประมาณทุก 90 ms ระหว่างหมุน ทำให้ปุ่มเดิมหายระหว่าง touch-down กับ touch-up ตอนนี้คงปุ่มไว้ 15 node แล้วเปลี่ยน attribute/content เฉพาะเมื่อ queue signature เปลี่ยน Active slot ยังสร้าง node ใหม่ได้เพราะเป็น display ที่ disabled ตัวอย่างนี้แสดงความสำคัญของ object identity ใน event-driven UI ไม่ใช่แค่ความเร็ว render

### 13.2 Persistence

| Key | ความหมาย |
|---|---|
| antworks-v5-level | ด่านที่เลือกอยู่ |
| antworks-v52-max | ด่านสูงสุดที่ปลดล็อก |
| antworks-v52-cleared | ด่านสูงสุดที่ผ่านแล้ว |
| antworks-music | เปิด/ปิดเพลง |
| antworks-sfx | เปิด/ปิดเอฟเฟกต์ |

readProgress รองรับ save เก่าโดยใช้ด่านปัจจุบันเป็น lower bound ของ unlock การเล่นซ้ำด่านเก่าหรือ restart ไม่ทำให้ maximum ลดลง เมื่อชนะจะบันทึกก่อนแสดง modal

localStorage มีขอบเขตตาม storage environment และ origin (scheme, host, port) ไม่ใช่ GitHub account, query string หรือ repository path เว็บใน origin เดียวกันควรใช้ key คนละชื่อ Private browsing การล้างข้อมูล ข้อจำกัด browser หรือเปลี่ยนเครื่องอาจทำให้ข้อมูลไม่อยู่ ไม่ใช่ cloud save หรือระบบ anti-cheat ที่ปลอดภัย

ปัจจุบันบันทึกด่านและ preference เสียงเท่านั้น ไม่บันทึก voxel, คิว หรือจำนวนมด active ระหว่างด่าน เมื่อโหลดใหม่จะสร้างด่านที่เลือกจาก seed

### 13.3 Undo

ก่อนเลือกกล่อง snapshot clone Typed Array, packet ใน lanes และ slots พร้อม left และ round เก็บสูงสุด 35 snapshot Undo pop state เดิมและล้าง animation มด/ก้อนตก มุมกล้อง เวลาเสียง และ time accumulator ไม่ได้ย้อนกลับ และ unlock ไม่ลดลง จึงเป็น logical undo ไม่ใช่การย้อนเวลาที่เหมือนเดิมทั้งหมด

Source: [Storage และ snapshot](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L76-L110), [renderUI](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L113-L136), [Audio preferences](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L146-L153).

## 14. Computational Complexity

ให้ M = N²H, F = จำนวนหน้าที่ renderer สร้าง, P = จำนวน packet ในคิวและ active, J = จำนวน snapshot

| Operation | Time complexity โดยประมาณ | เหตุผล |
|---|---|---|
| Index/neighbor | O(1) | Flattened array |
| makeModel | O(M) | เขียนทุก voxel หนึ่งครั้ง |
| candidates ทุกด้าน | O(N² + N log N) | 4 ด้าน ด้านละ N แนว แนวละไม่เกิน N ช่อง; sort candidate O(N) ตัว |
| candidates ตามกล้อง | O(N² + N log N) | O(N) เป้าหมายแรก, ray แต่ละเส้น O(N), ตัวอย่างคงที่ |
| applyGravity | O(M) | scan ทุกคอลัมน์ |
| successful step | O(N² + N log N + M) | หา candidate และ compact |
| makeQueue | O(M(N² + N log N + M)) | ลบประมาณ M ครั้ง และ scan ตอนเริ่ม crate |
| draw | O(M + F log F) | scan grid และ sort หน้า |
| snapshot | O(M + P) | clone logical state |
| history memory | O(J(M + P)) | J ≤ 35 ยังไม่รวม JS overhead |

เป็น simplified upper bounds ไม่ใช่ benchmark เวลาจริง ใน worst case generator ถูกครอบโดย O(M²) เมื่อ H≥1 ด่านขนาด 5,491 ก้อนมีการ scan grid position ราว 30 ล้านครั้งจาก full-world compaction ระหว่าง reference generation ยังไม่รวมการหา candidate และ allocation จึงไม่รับประกัน 60 FPS ในทุกเครื่อง

ลำดับการปรับปรุงที่น่าสนใจ: compact เฉพาะคอลัมน์ O(H), แยก pure transition ออกจาก visual records เพื่อไม่ allocate animation ตอน generate, เก็บ column heights และ cache visibility พร้อม invalidation, รักษา DOM identity, profile Canvas และย้าย generator ไป Web Worker ถ้า main-thread stall มีนัยสำคัญ

## 15. การทดสอบและ Debugging

ผลการจำลอง ordered policy ใน V5 ภายใต้กติกาด้านหน้าและ auto-rotation เป็นเวลา simulation ที่ nominal 1× ไม่ใช่เวลา benchmark หรือการเล่นจริงบนมือถือ

| Level | ก้อน | จำนวนกล่องที่เลือก | เวลา | ผล |
|---|---:|---:|---:|---|
| 1 | 125 | 10 | 34 s | Win |
| 2 | 216 | 11 | 39 s | Win |
| 3 | 512 | 32 | 143 s | Win |
| 4 | 1,000 | 51 | 293 s | Win |
| 5 | 2,535 | 151 | 996 s | Win |

ยืนยันว่ามี trajectory ที่ทดสอบแล้วชนะในเงื่อนไขดังกล่าว ไม่ใช่การพิสูจน์ครบทุกเส้นทาง V5.1 ทดสอบ DOM จำลอง, V5.2 ทดสอบ progression และเลือกด่านจำลอง, V5.3 ทดสอบ audio recovery จำลอง ผ่าน JavaScript syntax check ระหว่างการแก้ไข แต่ยังไม่มี automated test suite ที่ commit ไว้ และยังไม่ได้ยืนยันบนอุปกรณ์จริงครบถ้วน

ตัวอย่าง invariant test ที่เสนอ (ยังไม่ผูกเข้ากับเกม):

~~~js
function checkCounts(vox, lanes, slots, left) {
  const blocks = Array(7).fill(0);
  const capacity = Array(7).fill(0);
  for (const c of vox) if (c >= 0) blocks[c]++;
  for (const p of [...lanes.flat(), ...slots.filter(Boolean)]) {
    if (p.n <= 0) throw Error("Invalid packet");
    capacity[p.c] += p.n;
  }
  if (blocks.reduce((a, b) => a + b, 0) !== left)
    throw Error("Incorrect remaining count");
  if (blocks.some((n, c) => n !== capacity[c]))
    throw Error("Color capacity mismatch");
}
~~~

| Test case | Expected property |
|---|---|
| สร้างด่านเดิมสองครั้ง | Grid และคิวเหมือนเดิม |
| idx/unpack round trip | พิกัดกลับมาตรงทุกช่อง |
| Gravity | ไม่มีช่องว่างใต้ก้อนและ histogram สีเดิม |
| Candidate visibility | ทุก target อยู่ z = 0 ไม่ซ้ำและสีตรง bucket |
| มุมใกล้ cardinal boundary | ไม่มี invalid index และ tolerance ถูกต้อง |
| Collection | ลด voxel และ capacity สีเดียวกันหนึ่งหน่วย |
| Slot เต็มแต่สีอยู่ด้านอื่น | ไม่แพ้ก่อนเวลา |
| ผ่านด่านและย้อนด่านเก่า | Maximum unlock ไม่ลด |
| Undo | Logical counts และคิวคืนค่าเดิม |
| แตะปุ่มระหว่างหมุน | DOM node เดิมไม่ถูกแทนที่ |
| สลับแอป/เสียง interrupt | เกมไม่หยุดและ preference ไม่หาย |
| อุปกรณ์จริง | ตรวจ Safari/เบราว์เซอร์เป้าหมายและเสียงหลังสลับแอป |

## 16. แนวทางวิจัยและ Refactoring

เกมนี้เป็น numerical simulation ที่มี stochastic generation, constrained actions และ terminal objective จึงต่อยอดแนวคิด Optimization และ Econometrics ได้

### 16.1 State-space search และ Dynamic Programming

กำหนด action เป็นการเลือกหัวคิวที่ถูกกติกา หรือรอ/หมุน กำหนด cost จากเวลา จำนวนครั้งที่เลือก ช่อง blocked และ Undo เขียน Bellman equation แบบ finite horizon ได้ว่า

![Equation 23: bellman](docs/equations/23-bellman.svg)

เมื่อรวมเวลามุมกล้องและ scheduler state space มีขนาดใหญ่มาก Exact DP จึงไม่เหมาะกับกองใหญ่หากไม่ abstract state อาจใช้ Beam Search หรือ Monte Carlo Tree Search แบบ discretize เวลา ใช้ state hash และจำกัด rollout budget เพื่อสร้าง Hint ที่ดีขึ้น ส่วน A* ต้องมี state representation และ admissible heuristic หากต้องการอ้าง optimality ระบบ Hint ปัจจุบันยังไม่ได้ใช้วิธีเหล่านี้

### 16.2 Difficulty calibration แบบการทดลอง

กำหนดตัวชี้วัด: จำนวนก้อน/กล่อง, ความหลากหลายสีที่เข้าถึงได้, สัดส่วน slot blocked, เวลาจบ, อัตราชนะตาม policy มาตรฐาน ทดลอง heuristic และ random policy หลาย seed และใช้ common random seeds เพื่อเปรียบเทียบ design ลด Monte Carlo noise

ตัวอย่าง Logistic Model เพื่อประมาณความน่าจะเป็นที่จะชนะ

![Equation 24: logistic](docs/equations/24-logistic.svg)

X อาจประกอบด้วยจำนวนก้อน สี noise ขนาด patch และ queue fragmentation ต้องเก็บข้อมูลจำลองจริงหรือข้อมูลเล่นที่ผู้ใช้ยินยอม กำหนด player policy และทำ out-of-sample evaluation ก่อนนำไปใช้จริง ปัจจุบันยังไม่มีโมเดลประมาณค่าและไม่มี telemetry

### 16.3 Modularization

โครงสร้างที่เสนอสำหรับอนาคต ไม่ใช่ไฟล์ที่มีจริงใน V5.3

~~~text
index.html
style.css
src/
  state.js       # typed arrays, invariants, snapshots
  generator.js   # seeded model and reference queue
  visibility.js  # candidate sets, DDA
  physics.js     # pure column compaction
  rules.js       # actions and termination
  solver.js      # validation and hint search
  engine.js      # simulation clock
  renderer.js    # projection and drawing
  animation.js   # visual event processing
  audio.js       # scheduler and recovery
  storage.js     # persistence and migration
tests/
  rules.test.js
  generator.test.js
  visibility.test.js
~~~

ให้แยก pure functions และส่ง state dependency ชัดเจนก่อนเพิ่ม framework ปัจจุบัน global state ใน single-file สะดวกต่อ rapid prototyping แต่เมื่อระบบใหญ่ขึ้นจะเพิ่ม coupling และทำให้ test ยากขึ้น

## 17. แผนที่อ่านโค้ดและแบบฝึกหัด

แนะนำอ่าน source ตามระบบ ไม่จำเป็นต้องเริ่มจาก frame() ที่ยาวที่สุด

| หัวข้อ | Source ที่ pin ไว้ |
|---|---|
| Representation | [บรรทัด 7–15](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L7-L15) |
| Visibility | [บรรทัด 16–44](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L16-L44) |
| Gravity / generation | [บรรทัด 45–76](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L45-L76) |
| Progress / undo | [บรรทัด 78–110](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L78-L110) |
| UI / hint | [บรรทัด 111–144](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L111-L144) |
| Music / recovery | [บรรทัด 145–243](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L145-L243) |
| Rules / outcomes | [บรรทัด 244–245](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L244-L245) |
| Rendering / animation | [บรรทัด 246–260](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L246-L260) |
| Loop / input | [บรรทัด 261–262](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html#L261-L262) |

แบบฝึกหัดสำหรับผู้มีพื้นฐาน Python, Econometrics หรือ Numerical Methods:

1. เขียน idx/unpack ใน Python หรือ NumPy และตรวจ round-trip ทุกพิกัดของ N = 5
2. สร้างโลก 3×3×3 เก็บก้อนล่างหนึ่งก้อนและตรวจสมการอนุรักษ์
3. เขียน DDA 2D เปรียบเทียบกับ brute-force ray/rectangle intersection
4. เปลี่ยน gravity ให้ compact เฉพาะคอลัมน์ แล้วเทียบกับโค้ดเดิมบน board ที่สุ่มอย่างถูกต้อง
5. จำลอง ordered, greedy-visible และ random policy หลาย seed รายงานอัตราชนะ confidence interval และจำนวนครั้งที่เลือก
6. สร้าง state hash และ beam-search hint ที่จำกัด budget แล้วเทียบกับ heuristic ID ต่ำสุด
7. Profile browser ที่ด่าน 1,5,11 วัด frame duration และ generator latency ก่อน optimize
8. ทดสอบเสียงบน iPhone จริงโดยสลับแอปและล็อก/ปลดล็อกหน้าจอ

**หัวใจของงานคือแยก Game State, Transition Rules, Numerical Time และ Visualization ให้ชัดเจน** แบบจำลองที่ถูกต้องต้องทดสอบได้แม้ไม่มีภาพ และภาพที่สวยไม่ใช่หลักฐานว่า simulation ถูกต้อง

---

[English version](TECHNICAL_GUIDE_EN.md) · [Source baseline](https://github.com/Pokpongg/antworks/blob/d235eacbd47db42d9f6a39e9baded03ebb478393/index.html) · [Repository](https://github.com/Pokpongg/antworks)
