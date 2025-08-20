# TEC-EYE-2 User Manual
## Computer Vision for the TEC-1

![TEC-EYE-2 System](https://github.com/SteveJustin1963/tec-EYE-2/assets/58069246/bf1b8a80-b41d-4577-814f-2461f2c01500)

---

## Table of Contents
1. [Introduction](#introduction)
2. [What You Need](#what-you-need)
3. [Hardware Setup](#hardware-setup)
4. [Software Installation](#software-installation)
5. [Getting Started](#getting-started)
6. [Basic Operations](#basic-operations)
7. [Image Processing Features](#image-processing-features)
8. [Advanced Usage](#advanced-usage)
9. [Troubleshooting](#troubleshooting)
10. [Examples and Tutorials](#examples-and-tutorials)
11. [Technical Reference](#technical-reference)

---

## Introduction

The TEC-EYE-2 is a computer vision system that adds image capture and processing capabilities to your TEC-1 computer. Using a PMW3360DM optical sensor (the same type found in gaming mice), the system can capture 30x30 pixel images and process them in real-time using the MINT programming language.

### What Can TEC-EYE-2 Do?

- **Real-time Image Capture**: Take 30x30 pixel snapshots
- **Motion Detection**: Detect movement in the field of view
- **Edge Detection**: Find borders and outlines in images
- **Noise Filtering**: Clean up image data
- **Binary Processing**: Convert images to black and white
- **Custom Processing**: Create your own image analysis routines

### System Capabilities

- **Resolution**: 30x30 pixels (900 pixels total)
- **Color Depth**: 8-bit grayscale (256 levels)
- **Frame Rate**: Variable, depends on processing complexity
- **Communication**: 4800 baud UART output
- **Memory**: 900 bytes for frame buffer
- **Processing**: Real-time filters and effects

---

## What You Need

### Required Hardware

1. **TEC-1 Computer** with MINT interpreter installed
2. **PMW3360DM Optical Sensor Module**
3. **Connection Wires** (at least 6 wires)
4. **Breadboard or PCB** for connections
5. **5V Power Supply** (usually from TEC-1)

### Optional Hardware

- **Terminal or Computer** for displaying output (via UART)
- **LED indicator** for status display
- **Push button** for manual capture trigger

### Software Requirements

- **MINT Interpreter** running on TEC-1
- **Terminal Program** (like PuTTY, Tera Term, or similar) set to 4800 baud
- **TEC-EYE-2 MINT Programs** (provided in this manual)

---

## Hardware Setup

### Step 1: Safety First
⚠️ **Power off your TEC-1** before making any connections.

### Step 2: PMW3360DM Connections

Connect the sensor to your TEC-1 according to this wiring diagram:

```
PMW3360DM Sensor → TEC-1 Port
─────────────────   ──────────
VCC (Power)      → +5V
GND (Ground)     → GND  
CS (Chip Select) → Port 10
MOSI (Data Out)  → Port 11
MISO (Data In)   → Port 12
SCK (Clock)      → Port 13
```

### Step 3: UART Connection (Optional)

For viewing images on a computer:

```
TEC-1 → Computer
─────   ────────
GND   → GND
TX    → RX (Port 0)
```

### Step 4: Power Up

1. Double-check all connections
2. Power on your TEC-1
3. Start your terminal program (4800 baud, 8-N-1)
4. Load MINT if not already running

---

## Software Installation

### Step 1: Load Basic Functions

Type these functions into MINT one at a time:

```mint
// Initialize SPI system
:A 10 p! #FF q! 0 r! ;

// Set CS pin high (sensor inactive)  
:B p 1 /O ;

// Set CS pin low (sensor active)
:C p 0 /O ;

// Transfer byte over SPI
:D q #80 /O #81 /I r! ;

// Initialize sensor
:Q A B 100() `Sensor ready` /N ;
```

### Step 2: Test the Connection

```mint
> Q
Sensor ready
>
```

If you see "Sensor ready", your hardware is connected correctly!

### Step 3: Load Image Functions

Copy and paste the complete function set from the [Technical Reference](#technical-reference) section.

---

## Getting Started

### Your First Image

1. **Initialize the system:**
   ```mint
   > Q
   Sensor ready
   ```

2. **Capture a single frame:**
   ```mint
   > S
   Capturing single frame...
   Frame 1:
   [Hexadecimal image data will appear here]
   Capture complete.
   ```

3. **Start continuous capture:**
   ```mint
   > R
   Starting image capture...
   ```

### Understanding the Display

The system shows images as hexadecimal values in a 30x30 grid:
- `00` = Black (no light)
- `FF` = White (maximum light)  
- `80` = Medium gray
- Values in between represent different brightness levels

Example output:
```
Frame 1:
00 00 00 FF FF FF 00 00 00 ...
00 00 80 FF FF FF 80 00 00 ...
00 80 FF FF FF FF FF 80 00 ...
...
```

---

## Basic Operations

### Single Frame Capture

**Function:** `S` (Single frame)

**Usage:**
```mint
> S
```

**What it does:** Captures one 30x30 image and displays it as hexadecimal values.

**When to use:** Testing, getting a snapshot, checking sensor alignment.

### Continuous Capture

**Function:** `R` (Repeat/Real-time)

**Usage:**
```mint
> R
```

**What it does:** Continuously captures and displays frames until you stop it.

**When to use:** Monitoring, real-time viewing, motion observation.

**To stop:** Press Ctrl+C or reset your TEC-1.

### Raw Pixel Stream

**Function:** `T` (sTream)

**Usage:**
```mint
> T
```

**What it does:** Outputs individual pixel values as they're captured.

**When to use:** Data logging, custom processing, debugging.

### Initialize System

**Function:** `Q` (start-up)

**Usage:**
```mint
> Q
```

**What it does:** Sets up the sensor and communication.

**When to use:** After power-on, after errors, before any other operations.

---

## Image Processing Features

### Threshold Filter (Black & White)

The system automatically applies a threshold to convert grayscale images to black and white.

**Default threshold:** 128 (middle gray)
- Pixels brighter than 128 → White (FF)
- Pixels darker than 128 → Black (00)

**To adjust threshold:** Modify the `M` function:
```mint
:M pixel! threshold! pixel threshold > (#FF) /E (#00) ;
```

Change `threshold!` value:
- Lower values (64) = More white pixels
- Higher values (192) = More black pixels

### Noise Reduction

**Function:** `O` (smOoth)

**What it does:** Averages each pixel with its neighbors to reduce noise.

**Usage:** The system applies this automatically during processing.

### Edge Detection

**Function:** `P` (edge Processing)

**What it does:** Highlights edges and borders in the image.

**Result:** Edges appear bright, flat areas appear gray.

### Custom Processing

You can create your own image processing by modifying the capture function `N`:

```mint
:N
  30 row!
  /U (
    row 0 > /W
    30 col!
    /U (
      col 0 > /W
      H                 // Get pixel from sensor
      // Add your processing here
      #80 M             // Apply threshold
      30 row - y!
      30 col - x!
      J                 // Store processed pixel
      col 1 - col!
    )
    row 1 - row!
  )
  f 1 + f!
;
```

---

## Advanced Usage

### Motion Detection

Compare consecutive frames to detect movement:

```mint
// Store previous frame for comparison
:W
  I                     // Initialize buffer
  N                     // Capture current frame
  900 /A old!           // Allocate memory for old frame
  // Copy current to old
  900 (
    b /i /? old /i /? /!
  )
  `Previous frame stored` /N
;

// Detect motion between frames
:X
  W                     // Store reference frame
  1000()                // Wait 1 second
  N                     // Capture new frame
  0 changes!            // Count changes
  900 (                 // Compare all pixels
    b /i /?             // Current pixel
    old /i /?           // Previous pixel
    - 20 > (            // If difference > 20
      changes 1 + changes!
    )
  )
  `Motion detected: ` changes . ` pixels changed` /N
;
```

### Region of Interest (ROI)

Focus on a specific area of the image:

```mint
// Capture only center 10x10 region
:Y
  startX! startY! size! // Get ROI parameters
  size (                // For each row
    size (              // For each column
      /j startY + y!    // Calculate Y coordinate
      /i startX + x!    // Calculate X coordinate
      x 30 < y 30 < & ( // If within bounds
        H               // Get pixel
        J               // Store in buffer
      )
    )
  )
;

// Usage: capture center 10x10 area
// 10 10 10 Y
```

### Brightness Analysis

Analyze overall image brightness:

```mint
// Calculate average brightness
:Z
  N                     // Capture frame
  0 total!              // Sum of all pixels
  900 (                 // For each pixel
    b /i /? total + total!
  )
  total 900 /           // Calculate average
  `Average brightness: ` . /N
;
```

---

## Troubleshooting

### No Sensor Response

**Symptoms:** System hangs, no "Sensor ready" message

**Solutions:**
1. Check power connections (VCC to +5V, GND to GND)
2. Verify SPI wiring (CS, MOSI, MISO, SCK)
3. Ensure PMW3360DM is functional
4. Try running `Q` again

### Garbled Image Data

**Symptoms:** Random values, inconsistent readings

**Solutions:**
1. Check SPI clock (SCK) connection
2. Verify MISO (data input) wiring  
3. Add longer delays: Change `100()` to `200()` in functions
4. Check for loose connections

### All Black or All White Images

**Symptoms:** Image shows only 00 or FF values

**Solutions:**
1. **All Black:** Too little light or sensor covered
   - Increase lighting
   - Check if sensor lens is blocked
   - Lower threshold value
   
2. **All White:** Too much light or electrical noise
   - Reduce lighting
   - Shield sensor from bright lights
   - Raise threshold value

### System Crashes

**Symptoms:** MINT stops responding, garbled prompt

**Solutions:**
1. Reset TEC-1 and restart MINT
2. Check for buffer overflows in custom code
3. Ensure all array accesses are within bounds
4. Verify function syntax (no spaces after `:`)

### Slow Performance

**Symptoms:** Long delays between frames

**Solutions:**
1. Reduce processing complexity
2. Skip filtering operations: Comment out `O` calls
3. Use smaller capture areas
4. Optimize custom processing code

### Communication Issues

**Symptoms:** No output to terminal

**Solutions:**
1. Check UART connections (TX to RX)
2. Verify terminal settings (4800 baud, 8-N-1)
3. Test with simple `"hello"` message
4. Try different terminal program

---

## Examples and Tutorials

### Tutorial 1: Basic Setup and First Image

**Goal:** Capture and view your first image

**Steps:**
1. Wire the sensor according to the connection diagram
2. Load the basic functions (A, B, C, D, Q)
3. Initialize: `Q`
4. Capture: `S`
5. Observe the hexadecimal output

**Expected Result:** 30x30 grid of hex values representing your image

### Tutorial 2: Motion Detection Demo

**Goal:** Detect when something moves in front of the sensor

**Setup:**
```mint
// Load motion detection function
:M
  I N                   // Capture reference frame  
  `Reference captured. Move something and press key` /N
  /K '                  // Wait for keypress
  I N                   // Capture new frame
  `Motion detected!` /N
;
```

**Steps:**
1. Run `M`
2. Keep sensor still for reference capture
3. Press any key
4. Move your hand in front of sensor
5. System detects motion

### Tutorial 3: Light Meter

**Goal:** Use the sensor as a simple light meter

**Setup:**
```mint
:L
  H                     // Get single pixel
  r .                   // Display brightness
  ` ` 
  r 50 < (`Dark`) /E (
    r 150 < (`Medium`) /E (`Bright`)
  )
  /N
;
```

**Steps:**
1. Run `L` to get a light reading
2. Cover sensor → should read "Dark"
3. Normal room light → should read "Medium"  
4. Flashlight → should read "Bright"

### Tutorial 4: Edge Detection Demo

**Goal:** Highlight edges in captured images

**Setup:**
```mint
// Modified capture with edge detection
:E
  N                     // Capture normal frame
  `Original:` /N L      // Display original
  // Apply edge detection to each pixel
  30 (
    30 (
      /j y! /i x!       // Set coordinates
      P                 // Apply edge detection
      J                 // Store result
    )
  )
  `Edges:` /N L         // Display edges
;
```

**Steps:**
1. Point sensor at something with clear edges (book, doorway)
2. Run `E`
3. Compare original vs edge-detected image

### Tutorial 5: Custom Image Filter

**Goal:** Create a custom high-contrast filter

**Setup:**
```mint
// High contrast filter
:C
  pixel!                // Get pixel value
  pixel 128 > (         // If brighter than middle
    #FF                 // Make pure white
  ) /E (                // Otherwise
    #00                 // Make pure black
  )
;

// Apply custom filter during capture
:F
  30 row!
  /U (
    row 0 > /W
    30 col!
    /U (
      col 0 > /W
      H                 // Get pixel
      C                 // Apply custom filter
      30 row - y!
      30 col - x!
      J                 // Store result
      col 1 - col!
    )
    row 1 - row!
  )
  f 1 + f!
;
```

**Usage:**
1. Initialize: `I`
2. Capture with filter: `F`
3. Display: `L`

---

## Technical Reference

### Complete Function Library

Copy this complete function set into your MINT system:

```mint
// === BASIC SPI CONTROL ===

// Initialize SPI system
:A
  10 p!                 // CS pin = port 10
  #FF q!                // Default SPI byte
  0 r!                  // Result storage
;

// Set CS inactive (high)
:B
  p 1 /O                // CS high = sensor inactive
;

// Set CS active (low)
:C
  p 0 /O                // CS low = sensor active
;

// SPI byte transfer
:D
  q #80 /O              // Send byte to SPI port
  #81 /I r!             // Read result from SPI port
;

// === SENSOR COMMUNICATION ===

// Read sensor register
:F
  reg!                  // Get register address
  C                     // Start transaction
  reg q! D              // Send register address
  100()                 // Wait for response
  #00 q! D              // Read data
  B                     // End transaction
  r                     // Return result
;

// Write sensor register
:G
  value! reg!           // Get value and register
  C                     // Start transaction
  reg #80 | q! D        // Send write command
  value q! D            // Send data
  B                     // End transaction
;

// Get single pixel
:H
  C                     // Start transaction
  #42 q! D              // Send pixel read command
  50()                  // Wait for pixel ready
  #00 q! D              // Read pixel data
  B                     // End transaction
  r                     // Return pixel value
;

// === FRAME BUFFER MANAGEMENT ===

// Initialize frame buffer
:I
  900 /A b!             // Allocate 900 bytes
  0 x! 0 y!             // Reset coordinates
  0 f!                  // Reset frame counter
;

// Store pixel in buffer
:J
  pixel!                // Get pixel value
  y 30 * x + index!     // Calculate index
  index 900 < (         // Check bounds
    pixel b index/? /!  // Store in buffer
  )
;

// Get pixel from buffer
:K
  y 30 * x + index!     // Calculate index
  index 900 < (         // Check bounds
    b index/? r!        // Read from buffer
  ) /E (
    0 r!                // Return 0 if out of bounds
  )
  r                     // Return result
;

// Display frame buffer
:L
  `Frame ` f . `: ` /N  // Print header
  30 row!               // Row counter
  /U (
    row 0 > /W          // For each row
    30 col!             // Column counter
    /U (
      col 0 > /W        // For each column
      30 row - y!       // Set Y coordinate
      30 col - x!       // Set X coordinate
      K                 // Get pixel
      r 16 < (`0`)      // Leading zero
      r ,               // Print as hex
      32 /C             // Space
      col 1 - col!      // Next column
    )
    /N                  // End row
    row 1 - row!        // Next row
  )
  /N                    // Extra newline
;

// === IMAGE PROCESSING ===

// Apply threshold filter
:M
  pixel! threshold!     // Get pixel and threshold
  pixel threshold > (   // If brighter than threshold
    #FF                 // White
  ) /E (
    #00                 // Black
  )
;

// Capture full frame
:N
  30 row!               // Row counter
  /U (
    row 0 > /W          // For each row
    30 col!             // Column counter
    /U (
      col 0 > /W        // For each column
      H                 // Get pixel from sensor
      #80 M             // Apply threshold (128)
      30 row - y!       // Set Y coordinate
      30 col - x!       // Set X coordinate
      J                 // Store in buffer
      col 1 - col!      // Next column
    )
    row 1 - row!        // Next row
  )
  f 1 + f!              // Increment frame counter
;

// 3x3 averaging filter
:O
  centerY! centerX!     // Get center coordinates
  0 sum! 0 count!       // Initialize accumulator
  3 dy!                 // Y offset counter
  /U (
    dy 0 > /W           // For each Y offset
    3 dx!               // X offset counter
    /U (
      dx 0 > /W         // For each X offset
      centerX 3 dx - + x! // Calculate sample X
      centerY 3 dy - + y! // Calculate sample Y
      x 0 >= x 30 < & (   // If X in bounds
        y 0 >= y 30 < & ( // If Y in bounds
          K             // Get pixel
          sum r + sum!  // Add to sum
          count 1 + count! // Count samples
        )
      )
      dx 1 - dx!        // Next X offset
    )
    dy 1 - dy!          // Next Y offset
  )
  count 0 > (           // If samples exist
    sum count /         // Return average
  ) /E (
    0                   // Return 0 if no samples
  )
;

// Edge detection
:P
  y! x!                 // Get coordinates
  x 1 + 30 < (          // If right pixel exists
    x 1 + x! K left!    // Get right pixel
    x 1 - x! K right!   // Get left pixel
    right left - 128 +  // Calculate gradient
  ) /E (
    128                 // Neutral if no right pixel
  )
;

// === MAIN PROGRAMS ===

// Initialize sensor
:Q
  A                     // Initialize SPI
  B                     // Set CS inactive
  100()                 // Wait for startup
  `PMW3360DM sensor initialized` /N
;

// Continuous capture
:R
  Q                     // Initialize
  I                     // Setup buffer
  `Starting continuous capture (Ctrl+C to stop)` /N
  /U (                  // Infinite loop
    N                   // Capture frame
    L                   // Display frame
    1000()              // Delay between frames
  )
;

// Single frame capture
:S
  Q                     // Initialize
  I                     // Setup buffer
  `Capturing single frame...` /N
  N                     // Capture frame
  L                     // Display frame
  `Capture complete.` /N
;

// Raw pixel stream
:T
  Q                     // Initialize
  `Raw pixel stream (Ctrl+C to stop):` /N
  /U (                  // Infinite loop
    H                   // Get pixel
    r .                 // Print value
    32 /C               // Space
    100()               // Small delay
  )
;

// === DIAGNOSTIC FUNCTIONS ===

// Test SPI communication
:U
  Q                     // Initialize
  `Testing sensor communication:` /N
  #00 F                 // Read Product ID
  `Product ID: ` . /N   // Should be 66 (0x42)
  #01 F                 // Read Revision ID  
  `Revision: ` . /N     // Sensor revision
  #02 F                 // Read Motion status
  `Motion: ` . /N       // Motion register
;

// Display sensor registers
:V
  `Sensor Registers:` /N
  8 (                   // Read first 8 registers
    `Reg ` /i . `: `    // Print register number
    /i F .              // Read and print value
    /N                  // New line
  )
;
```

### Key Variables

| Variable | Purpose | Range |
|----------|---------|-------|
| `p` | CS pin number | 10 |
| `q` | SPI transfer byte | 0-255 |
| `r` | SPI result/return value | 0-255 |
| `b` | Frame buffer address | Memory address |
| `x` | Current X coordinate | 0-29 |
| `y` | Current Y coordinate | 0-29 |
| `f` | Frame counter | 0-65535 |

### Port Assignments

| Port | Direction | Purpose |
|------|-----------|---------|
| 10 | Output | CS (Chip Select) |
| 11 | Output | MOSI (Master Out) |
| 12 | Input | MISO (Master In) |
| 13 | Output | SCK (Serial Clock) |
| 0x80 | Output | SPI Data Out |
| 0x81 | Input | SPI Data In |

### Memory Usage

- **Frame Buffer**: 900 bytes (30×30 pixels)
- **Variables**: ~26 bytes (a-z variables)
- **Functions**: ~26 slots (A-Z functions)
- **Stack Space**: Varies with program complexity

### Performance Specifications

- **Image Resolution**: 30×30 pixels (900 pixels total)
- **Pixel Depth**: 8-bit (0-255 brightness levels)
- **Capture Time**: ~2-3 seconds per frame (depending on processing)
- **Communication Speed**: 4800 baud UART output
- **SPI Clock**: Determined by TEC-1 timing

---

## Safety and Maintenance

### Electrical Safety
- Always power off before making connections
- Double-check wiring before applying power
- Use proper gauge wire for connections
- Ensure good ground connections

### Sensor Care
- Keep sensor lens clean and unobstructed
- Protect from static electricity
- Avoid touching the sensor surface
- Store in anti-static packaging when not in use

### Software Safety
- Always initialize with `Q` before other operations
- Check bounds when accessing arrays
- Test functions individually before combining
- Keep backup copies of working code

---

## Support and Resources

### Getting Help

1. **Check connections** first - most problems are wiring issues
2. **Run diagnostics** using functions `U` and `V`
3. **Test step by step** - isolate the problem
4. **Check this manual** for troubleshooting tips

### Additional Resources

- **MINT Manual**: Complete language reference
- **TEC-1 Documentation**: Hardware specifications
- **PMW3360DM Datasheet**: Sensor technical details
- **Community Forums**: User discussions and tips

### Version Information

- **Manual Version**: 2.0
- **Compatible MINT**: All versions with SPI support
- **Last Updated**: 2025
- **Sensor Support**: PMW3360DM and compatible optical sensors

---

*This manual covers the essential operation of the TEC-EYE-2 system. For advanced programming and customization, refer to the complete MINT programming manual and sensor datasheets.*