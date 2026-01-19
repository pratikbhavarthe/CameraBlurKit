# CameraBlurKit

A React Native experiment that turns your camera feed into a live background with a frosted glass effect. The UI elements act as windows, revealing the camera through blurred layers.

## Overview

This app demonstrates an interesting visual technique where text and interface elements serve as masks for the camera feed. Instead of the camera being a separate view, it becomes part of the background, visible only through the UI components themselves.

## Features

- Live camera feed as background
- Dual-layer blur for depth effect
- User list with masked camera visibility
- Permission handling with fallback UI

## Built With

- Expo Camera
- Expo Blur
- React Native Masked View

## Getting Started

Install dependencies:

```bash
pnpm install
```

Run on iOS:

```bash
npx expo run:ios
```

Run on Android:

```bash
npx expo run:android
```

## How It Works

The app uses `MaskedView` to create a cutout effect. The camera feed sits behind blur layers, and the mask (your UI) determines where the blurred camera shows through. It's a simple technique that creates an interesting visual depth.

## Project Structure

```
components/
  Scene.tsx           # Main camera container
  MaskContent.tsx     # UI mask layer
  UserRow.tsx         # List item component
  PermissionState.tsx # Permission handling

hooks/
  useCamera.ts        # Camera permission logic

constants/
  camera.ts           # Blur and zoom settings
  user.ts             # Sample data
```

## License

MIT
