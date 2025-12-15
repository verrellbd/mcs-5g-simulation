# mcs-5g-simulation
---

### Step-by-Step Explanation 

---

#### **Step 1: System Parameters**

**What it does:** Define the simulation settings.

| Parameter | Value | Meaning |
|-----------|-------|---------|
| modOrder | 16 | 16-QAM modulation |
| bitsPerSymbol | 4 | Each symbol carries 4 bits |
| numCarr | 8192 | Number of OFDM subcarriers |
| SNR | 15 dB | Channel quality |
| cycPrefLen | 32 | Guard interval to prevent ISI |

**Multipath Channel:**
```
mpChan = [0.8; zeros(7,1); -0.5; zeros(7,1); 0.34]

Path 1: 0.8   (direct path, strongest)
Path 2: -0.5  (arrives 8 samples later)
Path 3: 0.34  (arrives 16 samples later)
```

---

#### **Step 2: Transmitter - Bit Generation & Modulation**

**What it does:** Create random data and convert to QAM symbols.
```
Random Bits → 16-QAM Modulator → Complex Symbols

Example:
Bits: 0110 → Symbol: (-0.32 + 0.95j)
Bits: 1101 → Symbol: (0.95 - 0.32j)
```

---

#### **Step 3: OFDM Modulation**

**What it does:** Convert symbols to time-domain signal for transmission.
```
QAM Symbols → IFFT → Add Cyclic Prefix → OFDM Signal

Cyclic Prefix: Copies end of symbol to beginning
              Protects against ISI from multipath
```

---

#### **Step 4: Channel - Multipath & Noise**

**What it does:** Simulate real wireless channel.
```
OFDM Signal → Multipath Channel → Add Noise → Received Signal
                    │                  │
              Creates ISI         Reduces SNR
              and distortion      
```

---

#### **Step 5: OFDM Demodulation**

**What it does:** Convert received signal back to frequency domain.
```
Received Signal → Remove Cyclic Prefix → FFT → Distorted Symbols

First scatterplot shows: Constellation BEFORE equalization
                        (symbols are rotated and scattered)
```

---

#### **Step 6: Channel Estimation & Equalization**

**What it does:** Reverse the channel distortion.
```
Channel Response (H) → FFT → Frequency Response

Equalization: Y / H = X
             (received / channel = original)

Second scatterplot shows: Constellation AFTER equalization
                         (symbols return to correct positions)
```

---

#### **Step 7: Demodulation & BER Calculation**

**What it does:** Convert symbols back to bits and measure errors.
```
Equalized Symbols → QAM Demodulator → Received Bits

BER = Number of Errors / Total Bits

Example: 50 errors / 32768 bits = 0.0015 (0.15%)
```

---

### Signal Flow Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                      TRANSMITTER                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Random    ┌─────────┐    ┌─────────┐    ┌─────────┐        │
│   Bits ───→│16-QAM   │───→│  OFDM   │───→│ Cyclic  │───→ TX │
│            │Modulator│    │  (IFFT) │    │ Prefix  │        │
│            └─────────┘    └─────────┘    └─────────┘        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Wireless Channel │
                    │   - Multipath    │
                    │   - AWGN Noise   │
                    └─────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       RECEIVER                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  RX    ┌─────────┐    ┌─────────┐    ┌─────────┐   Recovered│
│  ─────→│  OFDM   │───→│Equalizer│───→│16-QAM   │───→ Bits   │
│        │Demod(FFT)│    │  (Y/H)  │    │ Demod   │           │
│        └─────────┘    └─────────┘    └─────────┘            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  Calculate BER   │
                    │  Compare TX & RX │
                    └─────────────────┘
```

---

### Expected Output: Constellation Plots

**Before Equalization:**
```
        Q
        │    ○ ○
        │  ○ ○ ○ ○
        │○ ○ ○ ○ ○ ○    Scattered, rotated
────────┼────────────→ I   (distorted by channel)
        │○ ○ ○ ○ ○
        │  ○ ○ ○
        │
```

**After Equalization:**
```
        Q
        │  ● ● ● ●
        │  ● ● ● ●      Clean 16-QAM grid
────────┼────────────→ I   (channel effect removed)
        │  ● ● ● ●
        │  ● ● ● ●
        │
