Working with the controller in the Universal Title Controller software starts with an empty workspace divided into pages.

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/20ca090e-279b-425b-af2a-2f59af85abd9" />

The pages can be renamed as desired, with the page name displayed in the lower right corner of the workspace.
Next, the required "widgets" are added to the workspace by the user.

Widgets resemble windows—they have a caption and a workspace. The caption mainly consists of common buttons: lock, maximize, minimize, duplicate, open settings, and delete. The workspace of a widget is almost entirely unique for each widget type.

<img width="459" height="118" alt="image" src="https://github.com/user-attachments/assets/35ef2ba2-8dd0-4493-9116-a0151f7aa31c" />

Each widget is customizable. The settings window includes general options such as:  
* Name  
* Color  
* Z-Index  
* Hotkeys 

As well as individual settings for each widget.

# Label

The simplest widget doesn't even have a workspace—just a caption.  

# Variable Viewer

This widget displays the value of a selected global variable.
In the widget's properties, you can choose a variable from the list and specify whether to show the variable name in the widget's workspace.

# Region

This widget is similar to Label but includes a workspace where you can enter any custom text.

# Button

The button is a highly powerful widget that allows sending commands to vMix software and minimally interacting with the controller itself—for example, switching pages or synchronizing the vMix API state.

<img width="487" height="628" alt="image" src="https://github.com/user-attachments/assets/aa1d59b3-046f-4ec2-a1b3-1312c6541ddf" />

The **Button** widget provides the following custom properties:  
* **Image**  

  The path to the image that will be displayed as the widget's background  
* **Image Type**  
  * **Default**  

    The image is displayed on the button in full, regardless of its state  
  * **Default+Pressed**  

    The image is split into two equal parts. The left part is displayed if the button is not pressed or if its vMix API-dependent state indicates it is off. The right part is displayed in the opposite case.  
* **Style**  
  * **Momentary**  

    The button does not track its state and is always considered released unless currently being pressed  
  * **Toggle**  

    The button works as a toggle switch  
* **State Dependent**  

  The button monitors the vMix state and shows whether all state changes that could be made by this button's script are active.

  <img width="236" height="62" alt="image" src="https://github.com/user-attachments/assets/0edbb57f-07d0-4d05-ade0-534b7ae06512" />

* **Execute After Load**  

  Starts executing the script of this button immediately after the controller loads.  

* **Colorize Button**  

  Colors the button in the title color (usually only the title is colored, but there are exceptions).

The main configuration area of a button is the script editor.

<img width="497" height="206" alt="image" src="https://github.com/user-attachments/assets/3ccfe29b-c62e-4f09-862b-eff119136b4b" />

This semi-visual editor allows selecting a command from a list (primarily vMix API commands) and setting its parameters. String and numeric parameters support computed expressions, and recent versions have introduced support for the controller's global variables, which can be referenced by name.

Functions will be described in a separate wiki section.

# Text Widgets

The widgets below share common properties, such as:  

* **Table**  
  The data inside the text field is tabular, meaning each connected title corresponds to a portion of text separated by the `|` delimiter.  

* **Editable**  
  Enables or disables the ability to edit the text field within the widget's workspace.  

The main configuration area for text widgets is **binding to vMix title fields**.  

<img width="500" height="104" alt="image" src="https://github.com/user-attachments/assets/05b82c14-d510-446c-894a-ccf67c38bb23" />  

Different widgets bound to the same field **sync with each other**. If the text is modified within one widget, it updates across all connected titles.  

## Text Field  

The basic text widget. The **Style** parameter adds a file selection button to the workspace.  

## List  

A list that can be populated manually or via an external **Data Source**.  
- **Data Source** allows filling the widget with values from another list or data provided by a **Data Provider**.  

## Score  

* **Style**  
  Score display style (varies by sport).  

* **Active Buttons** (enabled only when *Style = Custom*)  
  For custom/specific sports, choose which buttons to display in the widget's workspace.  

* **Format String**  
  Formatting string for score output mainly for digits count.  

## Timer  

<img width="271" height="143" alt="image" src="https://github.com/user-attachments/assets/0ef04cc5-201d-405a-b883-f6cc8ea3aa1d" />

* **Format String**  
  Time formatting string (uses C#-style format specifiers, e.g., `"hh\:mm:\ss\.ff"`).  

* **Split Text**  
  Splits the time string into individual characters separated by `|` (e.g., `"1|2|:|0|5"` for "12:05").  

* **High Precision**  
  Updates the timer every 1/10th of a second instead of every full second.  

* **Events**  
  Triggers a named **Hotkey** when specified timer events occur (e.g., reaching zero or a preset interval).  

# Clock

This widget allows triggering Hotkeys at specific times and dates.

<img width="501" height="100" alt="image" src="https://github.com/user-attachments/assets/8eed8bbf-7e02-47b5-975d-cff78c432358" />

# Volume

## Audio Meter  

This widget controls volume levels and displays real-time audio output from **vMix**.  

### Key Properties:  
- **Target Selection**: Choose a specific **Bus** or **Input** for volume control.  
- **Display Style**: Toggle between *horizontal* or *vertical* meter orientation.  
- **Interactive Control**: Adjust volume directly via the widget (if enabled).  

# T-Bar
## T-Bar Widget  

This widget displays and controls the **vMix T-Bar** (transition lever).  

- **Style**  
  - *Horizontal* or *Vertical* orientation.  
- **Mode**  
  - **A/B**: Standard crossfade between two states.  
  - **Snap Back**: Automatically returns to neutral position after release.  

# Playlist

<img width="296" height="170" alt="image" src="https://github.com/user-attachments/assets/c498b20a-5b7b-48f4-9bc0-f2d5faee8891" />

This widget allows remote control of a playlist assigned to a specific vMix input.

# Hotkey Devices  

These widgets redirect commands from physical devices to Hotkey widgets.  

## MIDI Device  
Provides an interface for receiving commands from a **MIDI controller**. 

To access the **fader/encoder value** in scripts, use the **`P` variable**.  

<img width="500" height="126" alt="MIDI Device Interface" src="https://github.com/user-attachments/assets/66da781f-7f77-4957-93ba-034ff6f62289" />  

---  

## StreamDeck Device  
Provides an interface for receiving commands from an **Elgato StreamDeck controller**.  

<img width="499" height="97" alt="StreamDeck Device Interface" src="https://github.com/user-attachments/assets/b09c18d6-1747-43da-a4be-d69b9d28e1d9" />  

