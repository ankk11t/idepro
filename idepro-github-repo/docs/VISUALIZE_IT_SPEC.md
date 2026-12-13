# 🚀 "Visualize It" 3D Simulation Engine Specification

When triggered with `"visualize it"`, **Idepro** outputs a self-contained single-file HTML/JS simulation built on Three.js/WebGL.

## Required Capabilities

1. **Zero-Build Standalone Execution:** Runs directly in any browser or UI canvas via CDN-hosted Three.js with zero external build tools.
2. **Interactive Camera Controls:** Orbit, pan, and zoom controls to inspect internal subsystems and enclosures from any angle.
3. **Live Telemetry Sliders:** Real-time sliders for critical physical or system variables (e.g., core temperature, load current, ambient humidity, API throughput).
4. **Threshold Auto-Alerting:** Crossing safe operating limits automatically triggers:
   * A real-time visual state change on the 3D model (e.g., thermal red pulse / warning indicator).
   * A high-contrast UI alert banner.
   * A simulated SMS / Webhook notification card displaying timestamp and live telemetry payload.
5. **Togglable Component Labels:** A UI toggle (`Show/Hide Labels`) projecting crisp HTML callouts onto 3D coordinates for every key subsystem.
