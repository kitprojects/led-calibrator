# LED Color Calibrator

Calibrate RGBW LED strips against a reference display (iPhone/MacBook P3 screen).

## How it works

1. **index.html** - Calibration app. Shows color patches on screen, you adjust RGBW sliders until LED matches
2. **viewer.html** - Test calibrated colors with CCT slider or RGB picker

## Calibration Method

Uses RBF (Radial Basis Function) interpolation with thin-plate spline kernel:
- 17 calibration patches (5 whites, 6 saturated at 75%, 6 secondary at 100%)
- Hybrid brightness handling: normalizes dark colors to prevent color shift
- Smoothstep blend between normalized (dark) and direct (bright) at 30-70% value

## Usage

```bash
# Serve locally
python3 -m http.server 8080

# Open calibrator
open http://localhost:8080/index.html

# Open viewer
open http://localhost:8080/viewer.html
```

Enter your WLED IP, calibrate patches, then use viewer to test any color.

## Key insight

Don't calibrate dark colors directly - normalize to full brightness, apply calibration, then scale down. This prevents color shift at low brightness that plagues even professional colorimeters.
