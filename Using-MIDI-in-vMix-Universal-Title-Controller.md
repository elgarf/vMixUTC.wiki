# Using MIDI in vMix Universal Title Controller (UTC)

## 📌 Overview
The **MIDI Device widget** in vMix UTC allows binding physical MIDI controls to ExecLink actions. Since MIDI sends raw values (0-127), the `P` variable is used to process these inputs in commands and conditions.

## 🛠 Step-by-Step Setup

### 1. Adding MIDI Device
1. Open UTC → Right click on main field
2. Click *Add Widget* → *MIDI Device*  
3. Select your controller from dropdown

### 2. Binding Controls
1. Click *Add MIDI Mapping* in MIDI widget
2. Press *Learn* button  
3. Press/move control on your device  
4. Fill *Exec Link* field with link to your button
5. Use `P` variable in button command

## 📊 Value Processing Examples

### Buttons (Note On/Off)
```plaintext
*Condition(, , P, ==, 0)
	*SetText(c462cf71-ebc8-4ad9-88d1-f14f7e6a7e0e, 0, P)
*ConditionEnd()
```

### Faders
```plaintext
*SetBusXVolume(P*100/127, Master)
```