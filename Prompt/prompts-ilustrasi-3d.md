# Prompts Ilustrasi 3D — Gemini Image Generation
## Smart Environment Monitoring & Control — Lab Kalibrasi

> Copy-paste setiap prompt di bawah ke Gemini untuk generate gambar.
> Setiap prompt sudah dioptimasi untuk Gemini: deskripsi visual konkret, material spesifik, pencahayaan eksplisit, dan menghindari permintaan teks panjang (AI image generator lemah di text rendering).

---

## 1. Hardware Enclosure (Tampilan Luar — Product Shot)

```
A photorealistic 3D product render of a wall-mounted IoT environmental monitoring device, shot at a 3/4 front perspective angle with soft studio lighting and a clean white background.

The enclosure is a matte white ABS plastic rectangular box, 28cm wide x 22cm tall x 9cm deep, with smooth rounded edges, two visible PG9 black rubber cable glands on the bottom edge, and a brushed aluminum ventilation grill (40x40mm) on the lower-right side. Four recessed Phillips screw heads are visible at the corners of the front panel.

Dominating the upper two-thirds of the front panel is a recessed 4.3-inch Nextion TFT color touchscreen display with a thin black bezel, showing a dark blue UI background with two large circular radial gauge widgets side by side — the left gauge has a blue arc reading temperature, and the right gauge has a green arc reading humidity. Below the gauges, a thin horizontal colored status bar glows bright green.

Below the screen, centered horizontally, are three 5mm through-hole LEDs mounted in chrome bezels spaced 15mm apart — the left one glows bright green, the middle amber LED is dim/off, and the right red LED is dim/off. To the right of the LEDs are two small black tactile push buttons recessed into the panel.

On the bottom face of the enclosure: a female RJ45 Ethernet port with a connected gray Cat5e cable hanging down, a black PG9 cable gland with a braided shielded RS485 cable passing through connected to a cylindrical stainless steel sensor probe (12mm diameter, 60mm long) that hangs beside the enclosure on a 30cm cable. A second cable gland has a black 3-core AC power cable entering.

A small engraved label plate at the very bottom center of the front panel reads "v1.0". The wall behind the device is clean matte white painted drywall. Subtle drop shadow beneath the device. The overall look is industrial-grade but modern, similar to a Schneider Electric or Siemens wall-mount controller.

Style: product photography, 50mm lens equivalent, f/2.8 depth of field, two-point studio lighting with soft key light from upper-left and fill from right, subtle reflection on the screen glass surface. 16:9 aspect ratio.
```

---

## 2. Komponen Internal Hardware (Exploded/Open View)

```
A photorealistic 3D technical render showing the inside of an opened IoT device enclosure, viewed from a top-down isometric angle (approximately 45 degrees from above, 30 degrees rotated). The white ABS enclosure lid is removed and placed leaning against the left side of the box, revealing all internal electronics.

Inside the enclosure, a 35mm aluminum DIN rail runs horizontally across the middle. Mounted on and around the DIN rail are the following clearly visible and identifiable components:

TOP-LEFT ZONE (Processing): An ESP32-WROOM-32 development board (dark green PCB, 58mm x 25mm, with a silver metal RF shield labeled on the chip, a micro-USB port on one end, and two rows of gold pin headers soldered into a green prototype perfboard beneath it). Thin colored Dupont jumper wires fan out from the pin headers.

TOP-RIGHT ZONE (Communication): A small blue W5500 Ethernet module PCB (25mm x 30mm) with a silver RJ45 jack protruding toward the enclosure wall. Next to it, a tiny blue MAX485 RS485 transceiver module (15mm x 12mm PCB) with four pin headers and a green screw terminal block for the A/B differential pair.

BOTTOM-LEFT ZONE (Storage & Timing): A micro SD card breakout module (small red PCB with a silver SD card slot, a gold 16GB micro SD card partially inserted). Adjacent to it, a DS3231 RTC module (purple PCB, 25mm x 25mm, with a visible silver CR2032 coin cell battery and a tiny black IC chip with crystal).

BOTTOM-RIGHT ZONE (Power & Control, isolated): A compact black enclosed AC-DC power supply module (50mm x 30mm x 20mm, with AC input screw terminals and DC output wires). A small blue LM2596 DC-DC buck converter module with a blue potentiometer trim pot. A 30A relay module (blue plastic body, 50mm x 35mm, with a clear plastic arc chamber window, heavy-duty screw terminals for AC lines, and a 5V coil input header). The relay zone is separated from the logic zone by a clear acrylic partition barrier for electrical isolation.

WIRING: Organized colored wiring — red silicone wires for 5V power, black for ground, yellow twisted pair for RS485, blue thin wires for SPI data, white for I2C. Wires are bundled with small black nylon cable ties at routing points. A row of green screw terminal blocks (8-position) lines the bottom edge for external cable connections.

ADDITIONAL DETAILS: A glass fuse holder with a visible 5A glass fuse is mounted near the AC input. Two M3 nylon standoffs support the perfboard above the enclosure floor. Small white adhesive cable clips organize wire routing along the enclosure walls.

Style: technical product photography, evenly lit with soft diffused overhead lighting, slight depth-of-field blur on the farthest edge, clean white studio background, shadow under the enclosure box. The render should look like a high-quality electronics teardown photo from iFixit or Adafruit. 1:1 square aspect ratio.
```

---

## 3. Pengaplikasian Alat di Ruangan Lab Kalibrasi

```
A photorealistic 3D architectural interior visualization of a climate-controlled calibration laboratory room, viewed from a wide-angle perspective (24mm equivalent lens) standing at the doorway looking into the room.

THE ROOM: A rectangular room approximately 5m x 4m with 2.8m ceiling height. Walls are painted clean matte white. The floor is light gray anti-static vinyl sheet flooring with subtle seams. The ceiling has recessed 600x600mm LED panel lights providing bright, even 5000K daylight-white illumination. A glass door with an "Authorized Personnel Only" sign is on the right wall. A framed certificate with a blue and gold border hangs on the wall near the door.

LEFT WALL — THE IoT DEVICE: Our white ABS wall-mounted monitoring device is installed at 1.5m height. The 4.3-inch Nextion screen is clearly visible glowing with blue and green gauge graphics. A green LED is glowing on the front panel. A stainless steel cylindrical sensor probe hangs below the device on a short cable, measuring ambient air. A gray Ethernet cable runs neatly down the wall in a white cable duct channel to a small network switch near the floor. Below the device, a white industrial humidifier unit (approximately 40cm tall, boxy shape with a visible mist output nozzle on top producing a faint white water vapor plume) sits on the floor, connected to the wall device by a visible black power cable running through a white cable trunking.

CENTER — WORKBENCH: A long stainless steel laboratory workbench (2m x 0.8m) with an anti-static blue ESD mat on the work surface. On the bench: a Fluke 8845A digital multimeter (beige/gray front panel with LCD display), a set of precision gauge blocks in a wooden case (open, showing rows of polished steel blocks), a Beamex MC6 pressure calibrator, a glass-domed precision weight set with brass weights, and an Amprobe THWD-5 thermo-hygrometer reference instrument on a small stand. Overhead, a swing-arm LED task light is angled down. A black ergonomic office chair is pushed under the bench.

RIGHT SIDE: A tall gray metal cabinet (storage for calibration instruments) with glass doors showing shelves of instruments inside. On top of the cabinet, a small label printer.

A male technician (Southeast Asian, mid-30s) wearing a clean white lab coat with a visible ID badge, standing at the workbench, turning his head slightly to glance at the wall-mounted IoT monitoring device while holding a calibration instrument.

ATMOSPHERE: The room feels sterile, organized, and precisely controlled — every cable is neatly routed, surfaces are clean, and instruments are carefully placed. The lighting is bright and even with no harsh shadows.

Style: architectural interior visualization, photorealistic materials and textures (vinyl floor reflections, stainless steel bench, glass on cabinets), natural color grading with slight cool blue-white tone, rendered in Unreal Engine 5 quality. 16:9 widescreen aspect ratio.
```

---

## 4. Ilustrasi Studi Kasus (Before vs After — Split Comparison)

```
A 3D illustrated split-screen comparison image divided vertically down the exact center by a bold white dividing line. The left half is tinted with a warm amber/sepia color grade, and the right half is tinted with a cool clean blue-white color grade. Both halves show the same calibration laboratory room from the same camera angle (front-facing, slightly elevated).

LEFT HALF — "BEFORE" (Manual/Conventional):
The laboratory looks dated and slightly cluttered. Dim warm fluorescent tube lighting with a slight yellowish cast. On the wall, an old circular analog thermo-hygrometer (white dial face, 15cm diameter, with a needle pointer) hangs slightly tilted on a nail. Below it, a clipboard with a paper log sheet is pinned to the wall, with a pen dangling on a string — the paper has handwritten rows of numbers. A technician in a lab coat is standing on tiptoe reaching up to squint at the analog dial and writing on the clipboard with his other hand.

In the corner, a white humidifier unit is visibly OFF — the power plug is lying on the floor disconnected, and there is no mist. The workbench has scattered papers and a calculator alongside calibration instruments. On a shelf, instrument cases are stored without humidity protection. A desk fan is running instead of a proper climate control system. The overall feeling is manual, reactive, and uncontrolled.

RIGHT HALF — "AFTER" (IoT Smart System):
The same laboratory, but now bright, modern, and organized. Crisp LED panel lighting with clean white illumination. On the wall, the sleek white IoT monitoring device with the glowing Nextion touchscreen display showing blue and green gauge graphics, green LED indicator lit. The stainless steel sensor probe hangs neatly below.

The humidifier in the corner is ON — a visible plume of fine white mist rises from its nozzle, and its power cable routes neatly through wall-mounted cable trunking to the IoT device (showing automated relay control). On the workbench (clean, organized), a laptop screen shows the SURGE Dashboard with colorful real-time graphs and gauge widgets. A smartphone on the desk shows a Telegram chat notification with a green checkmark. Instrument cases on the shelf now have small silica gel packets visible, showing humidity awareness. The overall feeling is automated, proactive, and controlled.

VISUAL CONTRAST: The left side should feel noticeably darker, warmer, and more cluttered. The right side should feel brighter, cooler-toned, and meticulously organized. The dividing line creates a stark visual contrast. The composition emphasizes the transformation from manual to digital.

Style: 3D infographic illustration with photorealistic textures, clean and slightly stylized (similar to isometric architectural cutaway illustrations), even overhead lighting on both sides but with the color temperature shift creating the mood contrast. 16:9 widescreen aspect ratio.
```

---

## 5. View Monitoring Dashboard & Multi-Platform Control Ecosystem

```
A photorealistic 3D product showcase composition on a dark gradient background (deep navy blue at top fading to near-black at bottom), showing the complete IoT monitoring ecosystem as an interconnected multi-device display.

CENTER-FRONT (Hero Element): A modern 24-inch thin-bezel IPS monitor on a silver aluminum stand, angled 15 degrees to the left. The screen displays a web-based SURGE IoT Dashboard with a dark-themed UI:
- Header bar at top with the title and a green "Connected" status dot
- Two large circular radial gauge widgets side by side — left gauge has a blue gradient arc for temperature with a needle pointing to approximately 2 o'clock position, right gauge has a green gradient arc for humidity with a needle at approximately 10 o'clock
- Below the gauges, a smooth area chart spanning the full width showing 24 hours of historical data — two overlapping translucent colored areas (blue for temperature, green for humidity) with gentle curves, and two horizontal dashed lines indicating threshold boundaries
- Bottom section has a row of small status cards: a toggle switch widget glowing green, three mode selector buttons (one highlighted in blue), and system info tiles showing connection and storage indicators
- The overall dashboard design is clean, dark-themed, with subtle glassmorphism card effects

LEFT-REAR (Floating, tilted 20 degrees): A Samsung Galaxy smartphone in a realistic black frame, floating at an angle with a subtle shadow beneath it. The screen shows a Telegram chat interface with a notification message bubble in a dark chat background — the message has a yellow warning triangle icon and several lines of monospaced text in a structured format.

RIGHT-REAR (Floating, tilted 20 degrees opposite): The physical Nextion HMI 4.3-inch touchscreen display module (PCB visible on the back edge, 4-pin cable connector dangling) displaying the same gauge data as the dashboard but in a simplified embedded UI — large bold digits on a dark blue background with colored status indicators.

BOTTOM-CENTER (Foreground accent): The ESP32 development board (dark green PCB, visible silver RF shield, pin headers) connected to a small blue MAX485 module and a blue W5500 Ethernet module via thin colored jumper wires, sitting on a dark reflective surface. A subtle blue LED glow emanates from the ESP32 board's power indicator.

CONNECTING ELEMENTS: Faint glowing light-blue translucent curved lines (representing data flow paths) arc gracefully between the ESP32 board, the HMI display, the monitor dashboard, and the smartphone — creating a visual network topology showing how data flows from sensor to all endpoints. The lines pulse with a subtle gradient glow effect.

BACKGROUND ATMOSPHERE: Subtle out-of-focus bokeh light spots in blue and teal tones floating in the dark background. A very faint grid pattern on the dark surface where the ESP32 sits.

Style: tech product showcase photography (similar to Apple or Samsung product hero shots), cinematic lighting with dramatic key light from upper-left casting soft shadows, rim lighting on device edges, reflective dark surface, shallow depth of field with the monitor as the focal point and the smartphone/HMI slightly soft. 16:9 widescreen aspect ratio.
```

---

## Tips Generate di Gemini

### Optimasi Hasil
1. **Copy prompt UTUH** tanpa modifikasi — setiap kalimat sudah diposisikan untuk memberi konteks visual ke AI
2. Jika Gemini generate dalam bahasa lain, tambahkan di awal: `"Generate an image (do not add any text overlay):"` lalu paste prompt
3. Jika ada elemen yang kurang tepat, **re-prompt** dengan menambahkan satu kalimat koreksi spesifik di akhir, contoh:
   - `"Make the enclosure box more rectangular and less rounded"`
   - `"Make the laboratory brighter with whiter walls"`
   - `"Remove all text from the image"`

### Menghindari Masalah Umum
4. **Text/Label** — AI image generator buruk dalam menulis teks. Jika label penting (misal "v1.0"), edit manual di Canva/Figma setelah generate
5. **Wajah manusia** — Jika Gemini menghasilkan wajah aneh, tambahkan: `"The technician is seen from behind"` atau `"silhouette only"`
6. **Terlalu ramai** — Jika hasil terlalu cluttered, pecah menjadi 2 prompt terpisah (misal: ruangan saja, lalu close-up device saja) dan composite di editor

### Export untuk Skripsi
7. Generate di resolusi tertinggi yang tersedia
8. Simpan PNG untuk latar transparan, JPG untuk dokumen
9. Untuk konsistensi, generate semua gambar dalam satu sesi agar style mirip
10. Tambahkan caption/label menggunakan PowerPoint, Canva, atau Figma setelah generate
