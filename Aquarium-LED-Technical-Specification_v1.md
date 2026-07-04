# Engineering Specification
## Flagship Freshwater Planted Aquarium LED Light
**Technical Specification & Engineering Documentation**

---

## 1. Executive Summary

This document outlines the complete engineering specification for developing a **freshwater planted aquarium LED light** designed to objectively surpass current industry gold standards. The project targets aquascaping enthusiasts and professional aquascapers who demand optimal plant growth performance combined with exceptional aesthetic design.

### Project Objectives
* **Performance Target:** Surpass ADA Solar RGB in spectrum optimization, thermal longevity, and aesthetic design
* **Feature Target:** Exceed Chihiros WRGB II/Vivid 2 in application connectivity, LED density, and integrated smart features
* **Prototype Goal:** Develop fully functional prototype for validation
* **Production Goal:** Manufacture initial batch of 100 units
* **Cost Target:** Maintain BOM strictly under $90.00 USD per unit at 100-unit scale
* **Quality Standard:** Industry-grade design, avoiding consumer-level DIY solutions

### Key Differentiators

**Table 1: Competitive Differentiation Strategy**

| Feature | ADA Solar RGB | Chihiros Vivid 2 | Our Target |
| :--- | :--- | :--- | :--- |
| **LED Control** | No individual channel control | 3-channel RGB | 4-channel WRGB + individual dimming |
| **Connectivity** | No smart features | Bluetooth only | WiFi |
| **Thermal Design** | Passive, 2.6kg | Active fan cooling | Passive, optimized fins |
| **Waterproofing** | IP20 (ballast separate) | IP43 | IP67 fully sealed |
| **LED Density** | 160 LEDs / 130W | 160 LEDs / 130W | 180+ LEDs / 120W |

### Engineering Resources
* Digital Oscilloscope (100MHz+, 4-channel)
* Ammeter / Multimeter testing setup (precision 0.1%)
* Development boards (ESP32-WROOM-32, ESP32-S3)
* Thermal imaging camera (FLIR or equivalent)
* Fully functional Chihiros WRGB II unit for reference
* Standardized test aquarium (ADA 60P)
* PAR quantum sensor (Apogee or LI-COR)

---

## 2. Competitor Analysis

Before defining our architecture, we conducted comprehensive analysis of the three dominant products in the premium planted aquarium lighting market.

### 2.1 ADA Solar RGB Analysis

The ADA Solar RGB represents the gold standard for aesthetic design and spectrum quality in the aquascaping community.

**Table 2: ADA Solar RGB Specifications**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Power Consumption | 130W (90W typical) | High efficiency at rated load |
| LED Configuration | 160 RGB LEDs | 3-in-1 RGB package |
| Luminous Flux | 3,000-3,500 lm | Lower than competitors |
| Illuminance | ~21,000 Lux at 30cm | Center-point measurement |
| Color Temperature | 9,000-12,000K | Blue-shifted for water penetration |
| LED Lifetime | 30,000+ hours | Conservative estimate |
| Cooling | Passive (fanless) | Large extruded heatsink |
| Weight | 2.6kg (light unit) | Ballast separate (1.5kg) |
| Tank Coverage | 60-90cm | Single unit |
| Smart Features | None | External timer required |
| Retail Price | $715-900 USD | Premium positioning |

### 2.2 Chihiros WRGB II Analysis

**Table 3: Chihiros WRGB II Pro Specifications (45cm)**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Power Consumption | 56W | Size-dependent (37W-138W) |
| LED Configuration | 50 WRGB LEDs | 4-in-1 WRGB package |
| Luminous Flux | 5,000 lm | High efficacy |
| Cooling | Passive | Thin profile (18mm) |
| Smart Control | Bluetooth (My Chihiros App) | iOS and Android |
| Programming | Sunrise/sunset simulation | Time-based dimming |
| Waterproofing | IP43 | Splash resistant |
| Retail Price | $252 USD (Pro 45) | Excellent value |

### 2.3 Chihiros Vivid 2 Analysis

**Table 4: Chihiros RGB Vivid 2 Specifications**

| Parameter | Vivid 2 (10th Ed) | Vivid 2 Mate |
| :--- | :--- | :--- |
| Power Consumption | 130W | 125W |
| LED Configuration | 160 3-in-1 RGB | 140 3-in-1 RGB |
| Luminous Flux | 12,200 lm | 10,000 lm |
| Cooling | Active (built-in fan) | Active (built-in fan) |
| Smart Control | Bluetooth + Optional WiFi | Bluetooth |
| Waterproofing | IP43 | IP43 |
| Retail Price | $517 USD | $450 USD |

> **Critical Weakness Identified**
> The Vivid 2's active cooling fan creates two significant issues: (1) audible noise that detracts from the nature aquarium experience, and (2) potential failure point that could lead to thermal runaway. Our design will eliminate the fan entirely through optimized passive thermal management.

### 2.4 Competitive Target Specifications

**Table 5: Target Specifications Summary**

| Parameter | Our Target | vs ADA | vs Chihiros |
| :--- | :--- | :--- | :--- |
| Power | 120W | -8% | -8% |
| LED Count | 180+ WRGB | +12% | +12% |
| Luminous Flux | 10,000+ lm | +200% | Comparable |
| CRI | 90+ | Unknown | Unknown |
| PPE | 2.5+ umol/J | Unknown | Unknown |
| Cooling | Passive (no fan) | Match | Superior |
| Waterproofing | IP67 | Superior | Superior |
| Connectivity | BT + WiFi + MQTT | Superior | Superior |
| Target BOM | <$90 | -90% | -75% |

---

## 3. Phase 1: Reverse-Engineering Protocol

**Phase 1 Execution Timeline: 2 Weeks**

### 3.1 Oscilloscope Analysis
**Objective:** Map the PWM frequency, duty cycle, and dimming curves, specifically identifying if a logarithmic dimming curve is utilized.

**Table 6: Oscilloscope Test Matrix**

| Test ID | Parameter | Measurement Points | Expected Outcome |
| :--- | :--- | :--- | :--- |
| OSC-01 | PWM Frequency | Driver input, LED cathode | 300Hz-1kHz range |
| OSC-02 | Duty Cycle Range | 0%, 25%, 50%, 75%, 100% | 0-100% linear mapping |
| OSC-03 | Rise/Fall Time | LED current waveform | <10us for flicker-free |
| OSC-04 | Channel Independence| W, R, G, B channels | Individual PWM control |
| OSC-05 | Dimming Curve | 10-100% in 10% steps | Log vs linear analysis |

### 3.2 Ammeter Analysis
**Objective:** Measure forward voltage and drive current across individual channels to determine if LEDs are under-driven for longevity.

**Table 7: Ammeter Test Matrix**

| Test ID | Channel | Measurement | Expected Range |
| :--- | :--- | :--- | :--- |
| AMM-01 | White | Vf @ 100% duty | 2.7-3.0V |
| AMM-02 | Red (660nm) | Vf @ 100% duty | 2.0-2.4V |
| AMM-03 | Green | Vf @ 100% duty | 3.0-3.4V |
| AMM-04 | Blue (450nm) | Vf @ 100% duty | 3.0-3.4V |
| AMM-05 | All Channels | Current per LED | 50-200mA typical |

### 3.3 Thermal Camera Analysis
**Objective:** Execute time and ambient-temperature stress test to establish baseline thermal delta for heatsink design.

**Table 8: Thermal Test Matrix**

| Test ID | Ambient Temp | Power Level | Duration | Target Tj |
| :--- | :--- | :--- | :--- | :--- |
| THM-01 | 25C | 100% | 4 hours | <75C |
| THM-02 | 35C | 100% | 4 hours | <85C |
| THM-03 | 25C | 50% | 4 hours | Baseline |

**LED Junction Temperature Limits**
* **Maximum Junction (Tj_max):** 125C for Samsung LM301H
* **Recommended Operating (Tj_op):** <85C for 50,000hr L70
* **Target (Our Design):** <75C at 35C ambient, 100% power
* **Heatsink Thermal Resistance Target:** <0.5C/W

*Thermal Formula: T_j = T_a + P_LED x (R_theta_JC + R_theta_CS + R_theta_SA)*

---

## 4. Phase 2: Component Selection & PCB Architecture

**Phase 2 Execution Timeline: 3 Weeks**

### 4.1 LED Selection

**Primary White LEDs: Samsung LM301H**

**Table 9: Samsung LM301H Specifications**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Package | 3030 SMD | 3.0 x 3.0 x 0.65mm |
| Forward Voltage | 2.7V typical | @ 65mA, 25C |
| Forward Current | 65-200mA | Max 240mA |
| PPF | 0.49 umol/s | @ 65mA, 3500K |
| PPE | 2.75 umol/J | Industry-leading efficiency |
| CRI | 80 (CRI90 available) | CRI70: 2.92 umol/J |
| Lifetime (L70) | 50,000 hours | @ 85C Tj |

**LED Configuration Strategy (4-Channel WRGB)**
* **Channel 1 (White):** 100x Samsung LM301H @ 3500K, 65mA each = 17.5W
* **Channel 2 (Red):** 40x Osram Oslon 660nm, 350mA each = 30W
* **Channel 3 (Green):** 25x Green 520nm, 200mA each = 16W
* **Channel 4 (Blue):** 25x Royal Blue 450nm, 200mA each = 16W
* **Total:** 190 LEDs | ~80W LED + 20W overhead = 100W system

### 4.2 LED Driver Selection

**Table 10: Mean Well LDD-500L Specifications**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Input Voltage | 9-36V DC | Compatible with 24V system |
| Output Current | 500mA fixed | LDD-350L, LDD-700L available |
| Output Voltage | 2-32V | Current regulated |
| Efficiency | 95% | @ 24V input |
| PWM Dimming | 100Hz-1kHz | 3.5-8V logic level |
| Cost | ~$3.50/unit | Volume pricing |

> **Driver Selection Recommendation**
> For prototype phase, use Mean Well LDD modules for rapid development. For production, transition to AL8861-based custom driver circuits to reduce BOM cost by ~$10/unit.

### 4.3 PCB Specifications

**Table 11: MCPCB Specifications**

| Parameter | Specification | Rationale |
| :--- | :--- | :--- |
| Base Material | Aluminum 5052 | Good thermal conductivity |
| Thermal Conductivity | 2.0 W/mK minimum | Dielectric layer performance |
| Thickness | 1.6mm or 2.0mm | Mechanical stability |
| Copper Weight | 2oz (70um) | Current capacity |
| Surface Finish | ENIG (Au/Ni) | Corrosion resistance |
| Solder Mask | White (high reflectivity) | +5-10% light output |

### 4.4 Bill of Materials Analysis

**Table 12: Preliminary Bill of Materials**

| Category | Component | Qty | Unit Cost | Ext. Cost |
| :--- | :--- | :--- | :--- | :--- |
| LEDs | Samsung LM301H (3500K) | 100 | $0.18 | $18.00 |
| | Osram Oslon 660nm | 40 | $0.35 | $14.00 |
| | Green 520nm LED | 25 | $0.20 | $5.00 |
| | Royal Blue 450nm LED | 25 | $0.20 | $5.00 |
| Drivers | Mean Well LDD-500L | 4 | $3.50 | $14.00 |
| PCB | MCPCB 200x140mm | 1 | $4.50 | $4.50 |
| Controller | ESP32-WROOM-32 | 1 | $2.80 | $2.80 |
| Power | 24V/5A PSU (external) | 1 | $8.00 | $8.00 |
| Heatsink | Custom Al extrusion | 1 | $6.00 | $6.00 |
| Enclosure | Aluminum housing + diffuser | 1 | $5.00 | $5.00 |
| Misc | Connectors, screws, thermal pad | 1 | $3.00 | $3.00 |
| **Total BOM**| **(LDD drivers)** | | | **$75.30** |
| **Total BOM**| **(AL8861 drivers)** | | | **$66.70** |

> **BOM Cost Challenge**
> Initial BOM exceeds $90 target. Cost reduction strategies: (1) Negotiate LED volume pricing at 1K+ units, (2) Use AL8861 drivers for production, (3) Optimize heatsink extrusion design.

---

## 5. Phase 3: Schematic & Firmware Engineering

**Phase 3 Execution Timeline: 4 Weeks**

### 5.1 Controller Architecture

**Primary Controller: ESP32-WROOM-32**

**Table 13: ESP32-WROOM-32 Specifications**

| Parameter | Value | Application |
| :--- | :--- | :--- |
| Processor | Dual-core Xtensa LX6 @ 240MHz | Real-time PWM, WiFi stack |
| RAM | 520KB SRAM | Fade buffers, web server |
| Flash | 4MB (external) | Firmware, config storage |
| WiFi | 802.11 b/g/n | Cloud connectivity |
| Bluetooth | BLE 4.2 + Classic | App pairing, setup |
| PWM Channels | 16 independent | 4 channels x 4 LEDs each |
| Cost | ~$2.80 | Volume pricing |

**Pin Assignment**

**Table 14: ESP32 Pin Assignment**

| GPIO | Function | Direction |
| :--- | :--- | :--- |
| GPIO2 | White PWM | Output |
| GPIO4 | Red PWM | Output |
| GPIO5 | Green PWM | Output |
| GPIO18 | Blue PWM | Output |
| GPIO19 | NTC ADC | Input |
| GPIO21/22 | I2C SDA/SCL | Bidirectional |

### 5.2 Power Flow Design

**Power Flow Path**
```
24V DC Input (5A) --> 3.3V Buck (ESP32) --> Logic Control
24V DC Input (5A) --> LDD Drivers --> LED Arrays (4 channels)
```

**Power Budget**
* P_total = P_LED + P_overhead = 80W + 20W = 100W
* I_input = P_total / (V_in x efficiency) = 100W / (24V x 0.9) = 4.6A

### 5.3 Firmware Architecture

**Table 15: Firmware Platform Comparison**

| Aspect | WLED | Custom ESP-IDF |
| :--- | :--- | :--- |
| Development Time | 1 week (rapid) | 4-6 weeks |
| Features | Rich preset ecosystem | Custom, optimized |
| Aquarium-Specific | Requires modification | Native support |
| Recommendation | Prototype phase | Production |

**Recommended Approach: Hybrid Strategy**
1. **Phase 1 (Prototype):** Flash WLED for rapid testing and validation
2. **Phase 2 (Development):** Fork WLED, add aquarium-specific features
3. **Phase 3 (Production):** Custom ESP-IDF firmware optimized for our hardware

**Core Firmware Features**
* **16-bit Logarithmic Fade:** Implement lookup table for perceptually-linear dimming
* **Sunrise/Sunset Simulation:** 30-minute gradual transitions with color temperature shift
* **Over-Temperature Protection:** Gradual dimming at 75C, shutdown at 85C

**Communication Protocol**
* **Bluetooth LE:** Local control, initial setup, fallback
* **WiFi (Station Mode):** Cloud connectivity, remote control
* **MQTT:** Home automation integration (Home Assistant, etc.)
* **HTTP REST API:** Direct web interface

---

## 6. Phase 4: Thermal & Industrial Design

**Phase 4 Execution Timeline: 3 Weeks**

### 6.1 Thermal Management Calculations

**Heat Load Analysis**
* Q_total = P_LED x (1 - optical_efficiency) = 80W x 0.7 = 56W heat
* *Where optical efficiency is approximately 30% (70% of electrical power becomes heat).*

**Thermal Resistance Budget**
To maintain Tj < 75C at Ta = 35C:
* R_theta_total = (Tj - Ta) / Q = (75C - 35C) / 56W = 0.71 C/W

### 6.2 Heatsink Design

**Table 16: Heatsink Design Parameters**

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| Material | Aluminum 6063-T5 | Excellent thermal conductivity |
| Base Dimensions | 200 x 140 x 8mm | Match PCB size |
| Fin Height | 25mm | Vertical orientation |
| Fin Thickness | 1.5mm | Structural + thermal |
| Fin Count | 20 fins | 7mm spacing |
| Surface Treatment | Black anodized | +20% radiation |
| Target R_th | <0.5 C/W | Natural convection |

> **Heatsink Design Principles**
> * **Chimney Effect:** Vertical fins promote natural airflow
> * **Fin Spacing:** 7mm optimal for natural convection (boundary layer)
> * **Black Anodizing:** Increases emissivity from 0.1 (bare Al) to 0.9

### 6.3 IP67 Waterproofing Strategy

**Table 17: IP67 Implementation**

| Component | Method | Material |
| :--- | :--- | :--- |
| Front Cover (Diffuser) | Silicone gasket + screws | Frosted acrylic 3mm |
| Main Enclosure | Extruded Al tube + end caps | 6063-T5 anodized |
| End Caps | Silicone gasket + potting | Die-cast Al or PC |
| Cable Entry | Cable gland M12 | Nylon or brass |
| Internal Electronics | Conformal coating | Acrylic or silicone |

---

## 7. Phase 5: Manufacturing & Logistics

**Phase 5 Execution Timeline: 6 Weeks**

### 7.1 Cost Scaling Strategy

**Table 18: Cost Scaling Analysis**

| Volume | LED Cost | PCB Cost | Assembly | Total BOM |
| :--- | :--- | :--- | :--- | :--- |
| Prototype (1) | $50 (retail) | $25 (prototype)| Manual ($0) | ~$500 |
| 10 units | $35 | $12 | Manual ($50) | ~$180 |
| 100 units | $18 | $4.50 | PCBA ($15) | ~$65 |
| 1,000 units | $12 | $2.50 | PCBA ($8) | ~$42 |

### 7.2 Vendor Sourcing

**Table 19: Vendor Sourcing Matrix**

| Component | Vendor Options | Lead Time | MOQ |
| :--- | :--- | :--- | :--- |
| MCPCB Fabrication | JLCPCB, PCBWay, ALLPCB | 5-7 days | 5 pcs |
| LED Supply | LEDsBuy, Kingbright direct | 2-3 weeks | 1K pcs |
| Aluminum Extrusion | Shenzhen Alu Factory | 2-3 weeks | 100 pcs |
| PCBA Assembly | JLCPCB SMT, Seeed Fusion | 7-10 days | 5 pcs |
| Power Supply | Mean Well, SOSEN | 1-2 weeks | 50 pcs |

 
---

## 8. Project Timeline & Milestones

**Overall Project Duration: 18 Weeks**

**Table 21: Project Milestone Timeline**

| Phase | Duration | Key Deliverables | Go/No-Go |
| :--- | :--- | :--- | :--- |
| **Phase 1:** Reverse Engineering | Weeks 1-2 | Lab reports, thermal data, PWM analysis | Baseline established |
| **Phase 2:** Component Selection | Weeks 3-5 | BOM finalized, vendor quotes, samples | BOM <$90 validated |
| **Phase 3:** Schematic/Firmware | Weeks 6-9 | Working prototype, WLED functional | PWM dimming verified |
| **Phase 4:** Thermal/Mechanical | Weeks 10-12| Heatsink tested, enclosure sealed | Tj <75C verified |
| **Phase 5:** Manufacturing | Weeks 13-18| 100 units produced, QC passed | Yield >95% |

**Gantt Chart Overview**
```
Week: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18
      |--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|--|
P1:   [======]
P2:         [==========]
P3:                     [==============]
P4:                                 [======]
P5:                                         [==========]
      ^M1   ^M2         ^M3         ^M4     ^M5

M1: Reverse-engineering complete
M2: BOM frozen, vendors selected
M3: Functional prototype validated
M4: Thermal design verified
M5: 100 units delivered
```

---

## 9. Risk Assessment & Mitigation

**Table 22: Risk Register**

| Risk | Probability | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| Thermal management insufficient | Medium | High | Over-design heatsink, thermal modeling |
| LED availability/lead time | Medium | Medium | Dual-source, buffer stock |
| BOM cost exceeds target | High | High | AL8861 driver, volume negotiation |
| EMC test failure | Low | Medium | Pre-compliance testing, filtering |
| Firmware stability issues | Medium | Medium | WLED baseline, extensive testing |
| Waterproofing failure | Low | High | IP67 validation, gasket testing |

**Contingency Plans (Risk Response Strategies)**
* **Thermal Risk:** If passive cooling insufficient, add low-speed fan with thermal control
* **Cost Risk:** If BOM >$90, reduce LED count to 150 or use CRI80 instead of CRI90
* **Schedule Risk:** Parallel track WLED and custom firmware development
* **Supply Risk:** Maintain 2-week buffer stock of critical components

---

## 10. References

**Datasheets & Technical Documents**
1. Samsung Electronics. (2022). LM301H Middle Power LED Series for Horticulture Lighting, Datasheet Rev. 5.4.
2. Osram Opto Semiconductors. Oslon SSL 660nm Hyper Red LED Datasheet.
3. Mean Well Enterprises. (2013). LDD-L Series DC-DC Constant Current LED Driver Specification.
4. Diodes Incorporated. (2022). AL8861 40V 1.5A Buck LED Driver Datasheet, Rev. 5.
5. Espressif Systems. ESP32-WROOM-32 Datasheet.

**Competitor Product Information**
1. ADA (Aqua Design Amano). SOLAR RGB Product Specifications. `https://www.adana.co.jp/en/solar_rgb/`
2. Chihiros Aquatic Studio. WRGB II Pro LED Light Product Page.
3. Chihiros Aquatic Studio. RGB Vivid II 10th Edition Product Page.

**Industry Standards**
1. IESNA. (2020). IES LM-80-20: Measuring Luminous Flux and Color Maintenance of LED Packages.
2. UL LLC. (2019). UL 8750: Light Emitting Diode (LED) Equipment for Use in Lighting Products.
3. IEC. (2015). IEC 60529: Degrees of Protection Provided by Enclosures (IP Code).

---

**Document Control**
* **Version:** 1.0 | **Date:** March 2026 |