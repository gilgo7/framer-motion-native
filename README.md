# framer-motion-native

> Bring the power of [Framer Motion](https://www.framer.com/motion/) to **React Native** — declarative, physics-based animations with a familiar API.

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![npm](https://img.shields.io/npm/v/framer-motion-native)](https://www.npmjs.com/package/framer-motion-native)
[![React Native](https://img.shields.io/badge/React%20Native-%3E%3D0.60-green)](https://reactnative.dev/)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
  - [Animate opacity and scale](#animate-opacity-and-scale)
  - [Spring transitions](#spring-transitions)
  - [Gesture-driven animations](#gesture-driven-animations)
  - [Variants](#variants)
- [API Reference](#api-reference)
  - [motion components](#motion-components)
  - [Props](#props)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**framer-motion-native** is a React Native animation library that mirrors the declarative API of [Framer Motion](https://www.framer.com/motion/) — the most popular animation library for React on the web. It lets you use `motion.View`, `motion.Text`, and `motion.Image` components with `animate`, `initial`, `exit`, and `transition` props exactly as you would on the web, while using React Native's built-in `Animated` API under the hood.

If you already know Framer Motion, you already know framer-motion-native.

---

## Features

- ✅ **Familiar Framer Motion API** — `animate`, `initial`, `exit`, `transition`, `variants`
- ✅ **motion.View / motion.Text / motion.Image** — drop-in animated primitives
- ✅ **Physics-based spring animations** — natural-feeling motion out of the box
- ✅ **Keyframe animations** — animate through multiple states
- ✅ **Gesture animations** — `whileTap` and `whileHover` support
- ✅ **Variants** — orchestrate complex, coordinated animations
- ✅ **TypeScript support** — fully typed API
- ✅ **Zero native code** — works with Expo and bare React Native projects

---

## Installation

```bash
# npm
npm install framer-motion-native

# yarn
yarn add framer-motion-native
```

> **Peer dependencies:** React Native `>= 0.60` and React `>= 16.8` are required. No native linking needed.

---

## Quick Start

```jsx
import React from 'react';
import { motion } from 'framer-motion-native';

export default function App() {
  return (
    <motion.View
      initial={{ opacity: 0, scale: 0.8 }}
      animate={{ opacity: 1, scale: 1 }}
      transition={{ duration: 0.4 }}
      style={{ width: 100, height: 100, backgroundColor: '#6C63FF', borderRadius: 16 }}
    />
  );
}
```

Run this in your React Native project and watch the box fade and scale in on mount — that's it!

---

## Usage

### Animate opacity and scale

```jsx
import { motion } from 'framer-motion-native';

<motion.View
  animate={{ opacity: 1, scale: 1 }}
  initial={{ opacity: 0, scale: 0.5 }}
  transition={{ duration: 0.5 }}
  style={{ width: 120, height: 120, backgroundColor: '#FF6584' }}
/>
```

### Spring transitions

Use `type: 'spring'` for physics-based motion with `stiffness`, `damping`, and `mass` controls:

```jsx
<motion.View
  animate={{ translateY: 0 }}
  initial={{ translateY: -100 }}
  transition={{ type: 'spring', stiffness: 200, damping: 20 }}
  style={{ width: 100, height: 100, backgroundColor: '#43E97B' }}
/>
```

### Gesture-driven animations

```jsx
<motion.View
  whileTap={{ scale: 0.9 }}
  style={{ width: 150, height: 60, backgroundColor: '#F7971E', borderRadius: 12 }}
/>
```

### Variants

Variants let you define named animation states and propagate them through a component tree:

```jsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.1 },
  },
};

const itemVariants = {
  hidden: { opacity: 0, translateY: 20 },
  visible: { opacity: 1, translateY: 0 },
};

function AnimatedList() {
  return (
    <motion.View variants={containerVariants} initial="hidden" animate="visible">
      {items.map((item) => (
        <motion.View key={item.id} variants={itemVariants}>
          {/* ... */}
        </motion.View>
      ))}
    </motion.View>
  );
}
```

---

## API Reference

### motion components

| Component       | Description                            |
| --------------- | -------------------------------------- |
| `motion.View`   | Animated `View` component              |
| `motion.Text`   | Animated `Text` component              |
| `motion.Image`  | Animated `Image` component             |

### Props

| Prop           | Type                       | Description                                                                 |
| -------------- | -------------------------- | --------------------------------------------------------------------------- |
| `animate`      | `AnimationProps`           | Target animation state. Animates to these values when the component mounts or the value changes. |
| `initial`      | `AnimationProps \| false`  | Initial state before the `animate` transition plays. Set to `false` to disable mount animation. |
| `exit`         | `AnimationProps`           | State to animate to when the component is removed from the tree (requires `AnimatePresence`). |
| `transition`   | `TransitionProps`          | Controls how the animation plays (duration, easing, spring physics, delay, etc.). |
| `variants`     | `Variants`                 | Named animation states to share and orchestrate across a component tree.    |
| `whileTap`     | `AnimationProps`           | Animation to apply while the component is being pressed.                    |
| `style`        | `StyleProp<ViewStyle>`     | Standard React Native style prop.                                           |

#### `TransitionProps`

| Key         | Type                      | Default    | Description                                            |
| ----------- | ------------------------- | ---------- | ------------------------------------------------------ |
| `type`      | `'tween' \| 'spring'`     | `'tween'`  | Animation type.                                        |
| `duration`  | `number`                  | `0.3`      | Duration in seconds (tween only).                      |
| `ease`      | `string \| number[]`      | `'linear'` | Easing function name or cubic bézier array.            |
| `delay`     | `number`                  | `0`        | Delay before animation starts, in seconds.             |
| `stiffness` | `number`                  | `100`      | Spring stiffness (spring only).                        |
| `damping`   | `number`                  | `10`       | Spring damping (spring only).                          |
| `mass`      | `number`                  | `1`        | Spring mass (spring only).                             |

---

## Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository and create a new branch:
   ```bash
   git checkout -b feat/my-feature
   ```
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Make your changes** and add tests where applicable.
4. **Open a pull request** against the `main` branch with a clear description of your changes.

Please follow the existing code style and ensure all tests pass before submitting.

---

## License

Licensed under the [Apache License 2.0](LICENSE).
