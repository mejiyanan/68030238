# ชื่อ-นามสกุล และจำนวนครั้งที่ใช้ AI
ชื่อ-นามสกุล: น.ส.เมจิยานันท์ กันยะ

รหัสนักศึกษา: 68030238

ข้อสอบประจำตัว: เลข 1

ทำข้อ: 1

จำนวนครั้งที่ใช้ AI: 15 ครั้ง

# จำนวนครั้งที่ใช้ AI

Claim offer

Today 1:14 PM
222A50DA-33AF-4F6A-AC15-D9B09BBC124E.jpeg
ต้องทำยังไงบ้าง

จากภาพ นี่คือโจทย์ให้เขียนโปรแกรมควบคุม LED 8 ดวง (น่าจะใช้ Arduino หรือ FPGA/Microcontroller ตามที่อาจารย์สอน) โดยใช้ สวิตช์ 2 ตัว (+/-) เพื่อควบคุมการทำงานหลายอย่าง

สิ่งที่ต้องทำ
1. ใช้สวิตช์ 2 ตัวควบคุม "ความเร็ว" ของ LED
มีสวิตช์ +

มีสวิตช์ -

ปรับความเร็วได้ อย่างน้อย 8 ระดับ

เช่น

ระดับ 1 = 1000 ms

ระดับ 2 = 800 ms

...

ระดับ 8 = 100 ms

2. ใช้สวิตช์ 2 ตัวควบคุม "เริ่ม/หยุด" การเคลื่อนที่
ตัวอย่าง

กดสวิตช์หนึ่ง = Run

กดอีกสวิตช์ = Stop

หรือ

กดสวิตช์เดิมเพื่อ Pause/Resume ก็ได้ ถ้าอาจารย์อนุญาต

3. ใช้สวิตช์ 2 ตัวเลือก "รูปแบบการวิ่ง" ของ LED อย่างน้อย 8 แบบ
เช่น

วิ่งซ้าย → ขวา

วิ่งขวา → ซ้าย

วิ่งไปกลับ

ไฟกระพริบทุกดวง

ไฟวิ่งสองดวง

ไฟวิ่งจากกลางออกข้าง

ไฟวิ่งจากข้างเข้ากลาง

เปิดทีละสองดวง

รวมให้ได้ อย่างน้อย 8 Pattern

4. ใช้สวิตช์ 2 ตัวปรับ "ความสว่าง" ของ LED
ต้องเพิ่ม/ลดความสว่างของ LED ที่กำลังวิ่ง
เช่น

ระดับ 1 = 20%

ระดับ 2 = 40%

...

ระดับ 8 = 100%

โดยใช้ PWM ถ้าเป็น Arduino

หมายเหตุ (Remarks)
ใช้ LED 8 ดวง
การเคลื่อนที่หมายถึง "วิ่งไปและวิ่งกลับ"
เช่น

1
12
123
1234
12345
123456
1234567
12345678
2345678
345678
45678
5678
678
78
8
หรือ

1
2
3
4
5
6
7
8
7
6
5
4
3
2
1
สวิตช์ต้องกดได้ตลอดเวลา
เช่น ขณะไฟกำลังวิ่ง

เปลี่ยนความเร็วได้ทันที

เปลี่ยนความสว่างได้ทันที

เปลี่ยน Pattern ได้ทันที

หยุด/เริ่มได้ทันที

ไม่ใช่ต้องรีเซ็ตใหม่

สวิตช์มี 2 ตัว (+/-)
หมายถึงทุกเมนูใช้เพียง

SW+

SW-

ในการเพิ่ม/ลด หรือเลื่อนเมนู

ข้อสอบประจำตัว
ให้นำ เลข 4 หลักสุดท้ายของรหัสนักศึกษา

เอาเศษจากการหาร 4 (% 4)

แล้วบวก 1

ตัวอย่าง

รหัสท้าย 1234

1234 % 4 = 2

2 + 1 = 3

แสดงว่าทำ ข้อ 3

ส่งงาน
ส่งเป็น

GitHub Repository

และใน README.md ต้องมี

ชื่อ-นามสกุล

จำนวนครั้งที่ใช้ AI ช่วย

สรุปสิ่งที่ต้องทำ
✅ ใช้ LED 8 ดวง

✅ ใช้สวิตช์ 2 ตัว (+/-)

✅ ปรับความเร็วได้ 8 ระดับ

✅ เริ่ม/หยุดการวิ่งได้

✅ มีรูปแบบการวิ่งอย่างน้อย 8 แบบ

✅ ปรับความสว่างได้ 8 ระดับ

✅ เปลี่ยนค่าต่าง ๆ ได้ระหว่างที่ LED กำลังวิ่ง

✅ ส่งโค้ดขึ้น GitHub พร้อม README

ถ้าบอกได้ว่า ใช้บอร์ดอะไร (เช่น Arduino Uno, STM32, ESP32, Raspberry Pi Pico หรือ FPGA) และ เขียนภาษาอะไร (Arduino C/C++, Verilog, VHDL ฯลฯ) ผมช่วยวางโครงสร้างโปรแกรมหรือเขียนตัวอย่างโค้ดให้ได้ตรงกับอุปกรณ์ที่ใช้ครับ


ข้อสอบประจำตัว รหัสฉัน68030238

จากโจทย์ให้คำนวณดังนี้

เลข 4 หลักสุดท้ายของรหัสนักศึกษา = 0238 (หรือคิดเป็น 238)

นำไปหาร 4 หาเศษ

238
÷
4
=
59
238÷4=59 เศษ 2

จากนั้น

2 + 1 = 3

ดังนั้น ข้อสอบประจำตัวของคุณคือ ข้อ 3

นั่นคือคุณต้องทำ:

ใช้สวิตช์ 2 ตัวควบคุมการเคลื่อนที่ของ LED อย่างน้อย 8 รูปแบบ

ตัวอย่างรูปแบบการวิ่ง 8 แบบ เช่น

วิ่งซ้าย → ขวา

วิ่งขวา → ซ้าย

วิ่งไป–กลับ

ไฟกระพริบทุกดวง

วิ่งสองดวงพร้อมกัน

วิ่งจากกลางออกข้าง

วิ่งจากข้างเข้ากลาง

เปิด–ปิดสลับเลขคี่/เลขคู่

ถ้าบอกได้ว่าใช้ Arduino, ESP32, STM32 หรือบอร์ดอะไร และใช้ภาษาอะไร ผมช่วยออกแบบหรือเขียนโค้ดสำหรับ ข้อ 3 ได้เลยครับ


ได้ครับ ถ้าใช้ ESP32 กับบอร์ดของมหาวิทยาลัย ผมช่วยเขียนโค้ดให้ได้ แต่จากรูปโจทย์อย่างเดียว ยังไม่พอ เพราะแต่ละมหาวิทยาลัยต่อขา LED และสวิตช์ไม่เหมือนกัน

ขอรูปเพิ่ม 1 อย่าง คือ

รูปบอร์ด ESP32 ของมหาวิทยาลัย (ด้านที่มี LED และสวิตช์)

หรือ ไฟล์วงจร/Pin Assignment ที่อาจารย์ให้

เมื่อได้แล้วผมจะให้ครบดังนี้

✅ โค้ด ESP32 (.ino) สำหรับ Arduino IDE

✅ ใช้สวิตช์ 2 ตัว (+/-) เปลี่ยนแพทเทิร์น

✅ มีแพทเทิร์น LED 8 แบบตามข้อ 3

✅ อธิบายวิธีต่อวงจรและวิธีอัปโหลด

✅ อธิบายโค้ดทีละส่วน

ส่งรูปบอร์ดหรือไฟล์ Pin Assignment มาได้เลย แล้วผมจะเขียนโค้ดให้ตรงกับบอร์ดของมหาวิทยาลัยคุณครับ

IMG_9607C71A-821D-4AAB-9FB3-04A13BB44730.jpeg

ขอบคุณสำหรับรูปครับ เห็นว่าเป็น ESP32 บนบอร์ดฝึกของ KMUTT FIGHT และมี

LED 8 ดวง (แถวล่าง)

ปุ่มกดบนบอร์ด
ESP32 เสียบอยู่ตรงกลาง

แต่จากรูป ยังมองไม่เห็นเลข GPIO ที่ต่อกับ LED และปุ่ม จึงยังเขียนโค้ดที่อัปโหลดได้จริงไม่ได้ เพราะต้องรู้ว่า LED1–LED8 และ SW+ / SW- ต่อกับ GPIO ไหน

ช่วยส่งเพิ่มอีก 1 รูป

ถ่าย ใกล้ ๆ ตรง ESP32 และแถว LED ให้เห็นตัวหนังสือบนบอร์ด โดยเฉพาะ

GPIO ของ LED 8 ดวง

GPIO ของปุ่มกด (SW1, SW2)

หรือถ้ามีไฟล์ที่อาจารย์แจก เช่น main.cpp, pin.h, config.h หรือ lab3.ino ก็ส่งมาได้เลย

เมื่อได้หมายเลข GPIO แล้ว ผมจะเขียนให้ครบ

สำหรับข้อ 3 จะมีทั้งหมด 8 รูปแบบ เช่น

วิ่งซ้าย → ขวา

วิ่งขวา → ซ้าย

วิ่งไป–กลับ

กระพริบพร้อมกัน

เลขคี่–เลขคู่

จากกลางออกข้าง

จากข้างเข้ากลาง

วิ่งสองดวง

โดย

SW+ เปลี่ยนไปแพทเทิร์นถัดไป

SW- เปลี่ยนกลับแพทเทิร์นก่อนหน้า

เปลี่ยนได้ทันทีระหว่างที่ LED กำลังวิ่ง ตามที่โจทย์กำหนด

เมื่อส่งรูปที่เห็น เลข GPIO ชัด ๆ มาแล้ว ผมจะเขียนโค้ด ESP32 ทั้งไฟล์ .ino ให้พร้อมใช้งานได้เลยครับ

C:\Users\thana\Downloads\save\save.ino: In function 'void readButtons()':
C:\Users\thana\Downloads\save\save.ino:112:37: error: expected statement at end of input
  112 |     if (millis() - lastButton > 120)
      |                                     ^
C:\Users\thana\Downloads\save\save.ino:112:37: error: expected '}' at end of input
C:\Users\thana\Downloads\save\save.ino:111:44: note: to match this '{'
  111 |   if (prevNow != idlePrev && !prevPressed) {
      |                                            ^
C:\Users\thana\Downloads\save\save.ino:112:37: error: expected '}' at end of input
  112 |     if (millis() - lastButton > 120)
      |                                     ^
C:\Users\thana\Downloads\save\save.ino:93:20: note: to match this '{'
   93 | void readButtons() {
      |                    ^
exit status 1
Compilation error: expected statement at end of input






14:22






ไฟล์ถูกวางไม่ครบครับ — บรรทัด if (millis() - lastButton > 120) ต้องมี { } และโค้ดหลังจากนั้น
ลบฟังก์ชัน readButtons() เดิมทั้งหมด แล้ววางอันนี้แทน:
void readButtons() {
  bool nextNow = digitalRead(BTN_NEXT);
  bool prevNow = digitalRead(BTN_PREV);

  // BT1: ไปแพตเทิร์นต่อไป
  if (nextNow != idleNext && !nextPressed) {
    if (millis() - lastButton > 120) {
      nextPressed = true;
      lastButton = millis();
      changePattern(1);
    }
  }

  if (nextNow == idleNext) {
    nextPressed = false;
  }

  // BT2: ย้อนแพตเทิร์น
  if (prevNow != idlePrev && !prevPressed) {
    if (millis() - lastButton > 120) {
      prevPressed = true;
      lastButton = millis();
      changePattern(-1);
    }
  }

  if (prevNow == idlePrev) {
    prevPressed = false;
  }
}
และต้องมีโค้ดนี้อยู่ “หลังฟังก์ชันด้านบน” ด้วย:
void setup() {
  Serial.begin(115200);

  for (int i = 0; i < 8; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);
  }

  pinMode(BTN_NEXT, INPUT);
  pinMode(BTN_PREV, INPUT);

  delay(200);
  idleNext = digitalRead(BTN_NEXT);
  idlePrev = digitalRead(BTN_PREV);

  moveLed();
  lastMove = millis();
}

void loop() {
  readButtons();

  if (millis() - lastMove >= MOVE_DELAY) {
    moveLed();
    lastMove = millis();
  }
}
อย่าวางแค่ครึ่งหนึ่งของฟังก์ชัน ต้องมีวงเล็บปีกกา } ปิดครบทุกส่วนครับ


14:22







ใช้ในIDE






14:24






ถ้าใช้ VS Code ตามรูป ให้ใช้แบบ ESP-IDF ครับ — ไม่ใช้ไฟล์ .ino และไม่กด Compile จาก Arduino IDE
error ที่ขึ้นเกิดเพราะกำลังคอมไพล์ไฟล์นี้ใน Arduino IDE:
C:\Users\thana\Downloads\save\save.ino
ให้ทำตามนี้:
เปิดโฟลเดอร์โปรเจกต์ใน VS Code
เปิดไฟล์ main/main.c
วางโค้ดข้อ 3 แบบ app_main() ที่ผมส่งก่อนหน้านี้ลงในไฟล์นี้
ตรวจไฟล์ main/CMakeLists.txt ให้เป็น:
idf_component_register(SRCS "main.c"
                       INCLUDE_DIRS ".")
ใน VS Code กดปุ่ม Build / Flash ของส่วนขยาย ESP-IDF
ห้ามนำโค้ด main.c ไปวางใน Arduino IDE หรือไฟล์ .ino
สรุป:
Arduino IDE       → ต้องมี setup() และ loop()
VS Code ESP-IDF   → ต้องมี app_main()
สำหรับโปรเจกต์ในรูปของคุณ (main, CMakeLists.txt, sdkconfig) ให้ใช้ app_main() และคอมไพล์ใน VS Code ESP-IDF เท่านั้นครับ


14:24







เขียนในIDE






14:25






ได้ครับ — ด้านล่างคือโค้ดสำหรับ Arduino IDE โดยตรง ให้สร้าง Sketch ใหม่ชื่อ save.ino แล้วกด Ctrl+A ลบทั้งหมดก่อนวางโค้ดนี้
// ข้อ 3: LED 8 ดวง วิ่งได้ 8 รูปแบบ
// PUSH BT1 → GPIO32 : เปลี่ยนรูปแบบถัดไป
// PUSH BT2 → GPIO33 : ย้อนรูปแบบ

const byte ledPins[8] = {23, 22, 21, 19, 18, 5, 17, 16};

const byte BTN_NEXT = 32;
const byte BTN_PREV = 33;

const unsigned long MOVE_DELAY = 200;

// แต่ละแถวคือรูปแบบการวิ่งของ LED
const byte patterns[8][14] = {
  {0, 1, 2, 3, 4, 5, 6, 7, 6, 5, 4, 3, 2, 1}, // 1 ไป-กลับ
  {7, 6, 5, 4, 3, 2, 1, 0, 1, 2, 3, 4, 5, 6}, // 2 กลับ-ไป
  {0, 1, 2, 3, 4, 5, 6, 7},                    // 3 วนซ้ายไปขวา
  {7, 6, 5, 4, 3, 2, 1, 0},                    // 4 วนขวาไปซ้าย
  {0, 2, 4, 6, 1, 3, 5, 7},                    // 5 คู่ก่อนคี่
  {1, 3, 5, 7, 0, 2, 4, 6},                    // 6 คี่ก่อนคู่
  {3, 4, 2, 5, 1, 6, 0, 7},                    // 7 กลางออกนอก
  {0, 7, 1, 6, 2, 5, 3, 4}                     // 8 ปลายเข้ากลาง
};

const byte patternLength[8] = {14, 14, 8, 8, 8, 8, 8, 8};

byte currentPattern = 0;
byte stepIndex = 0;

bool idleNext;
bool idlePrev;
bool nextPressed = false;
bool prevPressed = false;

unsigned long lastMove = 0;
unsigned long lastButton = 0;

void allLedOff() {
  for (byte i = 0; i < 8; i++) {
    digitalWrite(ledPins[i], LOW);
  }
}

void moveLed() {
  allLedOff();

  byte ledNumber = patterns[currentPattern][stepIndex];
  digitalWrite(ledPins[ledNumber], HIGH);

  stepIndex++;

  if (stepIndex >= patternLength[currentPattern]) {
    stepIndex = 0;
  }
}

void changePattern(int direction) {
  if (direction == 1) {
    currentPattern++;

    if (currentPattern >= 8) {
      currentPattern = 0;
    }
  } else {
    if (currentPattern == 0) {
      currentPattern = 7;
    } else {
      currentPattern--;
    }
  }

  stepIndex = 0;

  Serial.print("Pattern: ");
  Serial.println(currentPattern + 1);

  moveLed();              // เปลี่ยนทันที
  lastMove = millis();
}

void readButtons() {
  bool nextNow = digitalRead(BTN_NEXT);
  bool prevNow = digitalRead(BTN_PREV);

  // PUSH BT1: แพตเทิร์นถัดไป
  if (nextNow != idleNext && nextPressed == false) {
    if (millis() - lastButton > 120) {
      nextPressed = true;
      lastButton = millis();
      changePattern(1);
    }
  }

  if (nextNow == idleNext) {
    nextPressed = false;
  }

  // PUSH BT2: แพตเทิร์นก่อนหน้า
  if (prevNow != idlePrev && prevPressed == false) {
    if (millis() - lastButton > 120) {
      prevPressed = true;
      lastButton = millis();
      changePattern(-1);
    }
  }

  if (prevNow == idlePrev) {
    prevPressed = false;
  }
}

void setup() {
  Serial.begin(115200);

  for (byte i = 0; i < 8; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);
  }

  pinMode(BTN_NEXT, INPUT);
  pinMode(BTN_PREV, INPUT);

  delay(200);

  // จำสถานะตอนยังไม่กดปุ่ม
  idleNext = digitalRead(BTN_NEXT);
  idlePrev = digitalRead(BTN_PREV);

  Serial.println("Ready");
  moveLed();
  lastMove = millis();
}

void loop() {
  readButtons();

  if (millis() - lastMove >= MOVE_DELAY) {
    moveLed();
    lastMove = millis();
  }
}
ใน Arduino IDE เลือก Tools > Board > ESP32 Arduino > ESP32 Dev Module แล้ว Upload ได้เลยครับ


14:25







ทำข้อ1 






14:30






ข้อ 1 สำหรับ Arduino IDE: LED 8 ดวงวิ่งไป–กลับ และใช้ปุ่ม 2 ตัวปรับความเร็วได้ 8 ระดับ
PUSH BT1 → GPIO32 เพิ่มความเร็ว
PUSH BT2 → GPIO33 ลดความเร็ว
ลบโค้ดเดิมทั้งหมด แล้ววางในไฟล์ .ino นี้:
// ข้อ 1: LED 8 ดวงวิ่งไป-กลับ
// BT1 เพิ่มความเร็ว, BT2 ลดความเร็ว
// ปรับได้ทั้งหมด 8 ระดับ

const byte ledPins[8] = {23, 22, 21, 19, 18, 5, 17, 16};

const byte BTN_PLUS  = 32;  // PUSH BT1
const byte BTN_MINUS = 33;  // PUSH BT2

// ระดับ 1 ช้าที่สุด -> ระดับ 8 เร็วที่สุด
const unsigned long speedDelay[8] = {
  800, 650, 500, 400, 300, 220, 150, 80
};

byte speedLevel = 3;  // เริ่มที่ระดับ 4
byte ledPosition = 0;
int direction = 1;

bool idlePlus;
bool idleMinus;
bool plusPressed = false;
bool minusPressed = false;

unsigned long lastMove = 0;
unsigned long lastButton = 0;

void showLed(byte position) {
  for (byte i = 0; i < 8; i++) {
    digitalWrite(ledPins[i], LOW);
  }

  digitalWrite(ledPins[position], HIGH);
}

void moveLed() {
  ledPosition += direction;

  if (ledPosition >= 7) {
    ledPosition = 7;
    direction = -1;
  }

  if (ledPosition == 0) {
    direction = 1;
  }

  showLed(ledPosition);
}

void showSpeedLevel() {
  Serial.print("Speed level: ");
  Serial.println(speedLevel + 1);
}

void readButtons() {
  bool plusNow = digitalRead(BTN_PLUS);
  bool minusNow = digitalRead(BTN_MINUS);

  // BT1: เพิ่มความเร็ว
  if (plusNow != idlePlus && plusPressed == false) {
    if (millis() - lastButton > 120) {
      plusPressed = true;
      lastButton = millis();

      if (speedLevel < 7) {
        speedLevel++;
        showSpeedLevel();

        // เปลี่ยนระดับและขยับ LED ทันที
        moveLed();
        lastMove = millis();
      }
    }
  }

  if (plusNow == idlePlus) {
    plusPressed = false;
  }

  // BT2: ลดความเร็ว
  if (minusNow != idleMinus && minusPressed == false) {
    if (millis() - lastButton > 120) {
      minusPressed = true;
      lastButton = millis();

      if (speedLevel > 0) {
        speedLevel--;
        showSpeedLevel();

        // เปลี่ยนระดับและขยับ LED ทันที
        moveLed();
        lastMove = millis();
      }
    }
  }

  if (minusNow == idleMinus) {
    minusPressed = false;
  }
}

void setup() {
  Serial.begin(115200);

  for (byte i = 0; i < 8; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);
  }

  pinMode(BTN_PLUS, INPUT);
  pinMode(BTN_MINUS, INPUT);

  delay(200);

  // อ่านสถานะตอนยังไม่กดปุ่ม
  idlePlus = digitalRead(BTN_PLUS);
  idleMinus = digitalRead(BTN_MINUS);

  showLed(ledPosition);

  Serial.println("LED Speed Control Ready");
  showSpeedLevel();
}

void loop() {
  readButtons();

  if (millis() - lastMove >= speedDelay[speedLevel]) {
    moveLed();
    lastMove = millis();
  }
}
สายต่อใช้ชุดเดิม:
LED 1–8 → GPIO23, GPIO22, GPIO21, GPIO19,
           GPIO18, GPIO5, GPIO17, GPIO16

PUSH BT1 → GPIO32
PUSH BT2 → GPIO33


14:30
