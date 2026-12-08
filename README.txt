J.A.R.V.I.S. Engineering Command — Web UI Prototype 0.3

OPEN
1. Extract this ZIP.
2. Open index.html in a modern browser.
3. For microphone input, use HTTPS hosting or localhost and grant microphone permission.
   Browser speech recognition support varies; Chrome/Edge generally provide the best support.
4. Speech output uses the browser's built-in speech synthesis where available.

VOICE
- Start Listening: speak an English command; it is transcribed into the command console.
- Speak Responses: enabled by default; JARVIS reads the command router's response aloud.
- Read Response: replays the most recent response.

CURRENT CAPABILITIES
- Responsive JARVIS-themed interface and workspace navigation.
- Command routing to engineering, CAD, simulation, reverse engineering, code and electronics.
- Voice input/output using browser speech APIs where supported.
- CAD design-brief inputs and engineering planning forms.

LIMITATIONS
- This is still a front-end prototype. Voice commands are routed by simple local keyword matching,
  not an AI model. Real AI conversation, CAD geometry generation/export, simulation solving,
  camera tracking and cloud project storage require connected backend services.
- Microphone recognition support depends on browser/device. If the mic button is unavailable,
  use a supported browser and allow microphone access.
