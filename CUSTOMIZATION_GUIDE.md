# IronMan Gesture Control - Customization Guide

This guide explains how to customize the gesture-based state machine to perform your own custom actions.

## Overview

The IronMan project uses a gesture recognition system that detects hand gestures and triggers state transitions. Each state transition can execute custom actions that you define.

## Architecture

```
User's Hand Gesture
    ↓
GestureDetector (detects: PINCH, FIST, FINGER_UP)
    ↓
GestureEvent (enum)
    ↓
GestureStateMachine (processes events, manages states)
    ↓
Action Functions (YOUR CUSTOM CODE!)
```

## Where to Add Your Custom Actions

### Option 1: Edit `src/gesture_actions.py` (Recommended)

This file contains all the action classes and functions. You can:

1. **Modify existing actions** - Change what happens when a gesture is detected
2. **Add new action classes** - Create entirely new behaviors
3. **Use the provided templates** - Extend the `Action` base class

#### Example: Modify an existing action

```python
class SelectObjectAction(Action):
    def execute(self, context):
        # YOUR CUSTOM CODE HERE
        print("Entering SELECTING mode")

        # Example: Control external hardware
        # arduino.send_signal("LED_ON")

        # Example: Update application data
        context['selected_object'] = find_object_under_cursor()

        # Example: Play a sound
        # play_sound("select.wav")
```

#### Example: Create a new action

```python
class MyCustomAction(Action):
    def __init__(self, param1, param2):
        self.param1 = param1
        self.param2 = param2

    def execute(self, context):
        print(f"Custom action with {self.param1} and {self.param2}")
        # Your custom logic here
```

### Option 2: Use Function-Based Actions

Instead of classes, you can use simple functions:

```python
def my_custom_function(context, from_state, to_state, event):
    print(f"Transitioning from {from_state} to {to_state}")
    print(f"Triggered by: {event}")
    # Your custom logic here
```

## How to Register Your Custom Actions

Edit the `setup_state_machine()` function in `src/main.py`:

```python
def setup_state_machine():
    state_machine = GestureStateMachine(context)

    # Add your custom transition
    state_machine.add_transition(
        AppState.IDLE,           # From this state
        GestureEvent.PINCH,      # When this gesture occurs
        AppState.EDITING,        # Go to this state
        MyCustomAction()         # Execute this action
    )

    return state_machine
```

## Common Use Cases

### 1. Control External Hardware (e.g., Arduino, Raspberry Pi)

```python
import serial

class ControlLEDAction(Action):
    def __init__(self, led_state):
        self.led_state = led_state

    def execute(self, context):
        # Send command to Arduino via serial
        ser = serial.Serial('COM3', 9600)
        ser.write(f"LED:{self.led_state}\n".encode())
        ser.close()
```

### 2. Trigger System Commands

```python
import subprocess

class ScreenshotAction(Action):
    def execute(self, context):
        # Take a screenshot
        subprocess.run(["scrot", "screenshot.png"])
        print("Screenshot saved!")
```

### 3. Control Media Playback

```python
from pynput.keyboard import Controller, Key

class PlayPauseAction(Action):
    def execute(self, context):
        keyboard = Controller()
        keyboard.press(Key.media_play_pause)
        keyboard.release(Key.media_play_pause)
```

### 4. Send HTTP Requests

```python
import requests

class TriggerAPIAction(Action):
    def execute(self, context):
        response = requests.post(
            'https://api.example.com/trigger',
            json={'event': 'gesture_detected'}
        )
        print(f"API response: {response.status_code}")
```

### 5. Update a GUI Application

```python
class UpdateUIAction(Action):
    def __init__(self, ui_controller):
        self.ui = ui_controller

    def execute(self, context):
        # Update UI elements
        self.ui.set_status("Object selected")
        self.ui.highlight_element(context.get('selected_object'))
```

## The Context Object

The `context` dictionary is shared across all actions and can store application state:

```python
# In main.py setup:
context = {
    'selected_object': None,
    'is_editing': False,
    'custom_data': [],
    'score': 0,
    # Add any data you need
}

# In your action:
class IncrementScoreAction(Action):
    def execute(self, context):
        context['score'] += 1
        print(f"Score: {context['score']}")
```

## Complete Example: Custom Smart Home Controller

```python
# In gesture_actions.py

import requests

class SmartHomeAction(Action):
    def __init__(self, device, command):
        self.device = device
        self.command = command

    def execute(self, context):
        print(f"Controlling {self.device}: {self.command}")
        requests.post(
            'http://smart-home-hub.local/api/control',
            json={'device': self.device, 'command': self.command}
        )

# In main.py setup_state_machine():

# PINCH gesture turns on lights
state_machine.add_transition(
    AppState.IDLE,
    GestureEvent.PINCH,
    AppState.SELECTING,
    SmartHomeAction('living_room_lights', 'on')
)

# FIST gesture turns off lights
state_machine.add_transition(
    AppState.IDLE,
    GestureEvent.FIST,
    AppState.IDLE,
    SmartHomeAction('living_room_lights', 'off')
)
```

## Testing Your Custom Actions

Run the application:

```bash
cd D:\PersonalProjs\IronMan\src
python main.py
```

The console will print action messages when gestures are detected. Use these prints to debug your custom actions.

## Available States

- `AppState.IDLE` - Default state, waiting for input
- `AppState.SELECTING` - Selection mode
- `AppState.EDITING` - Editing mode
- `AppState.CREATING` - Creating mode

## Available Gestures

- `GestureEvent.PINCH` - Thumb and index finger pinched together
- `GestureEvent.FIST` - Closed fist
- `GestureEvent.FINGER_UP` - Index finger pointing up
- `GestureEvent.NONE` - No gesture detected

## Tips

1. **Start simple** - Modify existing actions first before creating new ones
2. **Use print statements** - They help debug what's happening
3. **Test thoroughly** - Gestures can be triggered accidentally, add safeguards
4. **Use the context** - Share data between actions via the context dictionary
5. **Add cooldowns** - The main.py already has gesture cooldown to prevent rapid-fire triggers

## Need Help?

- Check `src/gesture_actions.py` for more examples
- Review `src/main.py` to see how actions are registered
- Look at `src/state_machine/GestureStateMachine.py` for the state machine implementation
