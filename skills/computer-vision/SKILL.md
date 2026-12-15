---
name: gmi-computer-vision
description: Pose tracking and signal quality rules for GMI.
---
# GMI vision
Reference: https://github.com/yinli113/mediapipe-movement-quality
Use MediaPipe Pose Landmarker; separate acquisition, confidence gating, filtering, event detection and rendering. Test camera startup independently from model loading. Do not connect graph segments across tracking gaps. Use monotonic timestamps, verify coordinate conventions, avoid treating inferred depth as calibrated measurement. Validate event counts against manually annotated recordings; use separate synthetic tests. Never label a low-confidence frame an incorrect exercise. Do not save or upload camera frames by default.