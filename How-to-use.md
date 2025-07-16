# PulseMeeter — Overview and Usage Guide

**PulseMeeter** is an audio routing and grouping tool for Linux, built on top of PulseAudio and PipeWire. It lets you create and control **virtual devices** called **groups** (this term is used here for clarity), which organize audio routing between hardware, applications, and each other.

---

## ✨ Core Concept

PulseMeeter’s main idea is the use of **groups** — which are **virtual devices** you create dynamically to manage audio flow. These groups are the main building blocks of PulseMeeter’s routing graph.

> Additionally, PulseMeeter supports **hardware devices**, which are abstractions of physical inputs and outputs allowing limited control such as selecting channels. Hardware devices are **not groups**.

---

## 🔧 Device Types

PulseMeeter handles four main device types:

### 1. Hardware Inputs

- Physical input devices like microphones or audio capture cards  
- Allow channel selection and basic control  
- These are **not groups**

### 2. Hardware Outputs

- Physical output devices like speakers or headphones  
- Allow channel and port configuration  
- These are **not groups**

### 3. Virtual Inputs (group inputs)

- Virtual devices that appear as **output devices** to the system  
- Applications send audio to these  
- These are the **groups** you create and control

### 4. Virtual Outputs (group outputs)

- Virtual devices that appear as **input devices** to the system (like virtual microphones)  
- Applications receive audio from these  
- Also **groups**

---

## 🔄 Routing Audio

You can route audio freely between hardware devices and virtual devices (groups). Examples include:

- Hardware microphone → Virtual Output (group output) → Application like OBS or Discord  
- Noisetorch microphone → Virtual Output (group output) → Application like OBS or Discord  
- Application audio → Virtual Input (group input) → Multiple hardware outputs simultaneously  
- Hardware microphone → Hardware Output → Listen to microphone input on a hardware output  

---

## ⚙️ Options When Creating Devices or Groups

- For **hardware devices**: select the physical device and choose active channels  
- For **virtual devices** (groups): define channel maps (mono, stereo, 5.1, etc.)  
- Configure port connections to route audio precisely (e.g., port 0 to ports 0–3)  
- Dynamically create, connect, and manage groups and hardware devices

---

## 🎛 Application Routing

PulseMeeter controls how applications see and use audio devices. It uses standard PulseAudio application output control, but unlike standard PulseAudio, apps only see the **virtual devices** (groups) you create.

> This design enforces organized audio routing and grouping, preventing apps from connecting directly to hardware devices and encouraging the use of your custom routing graph.

---

## ✅ Example: Routing a Microphone to Discord and OBS

1. Create a **hardware input** device for your physical microphone  
2. Create two **virtual outputs (group outputs)**  
3. Connect the hardware input’s ports to both group outputs  
4. In Discord and OBS, select the group outputs as the microphone device

---
