# README - **_`@arpadroid/signals`_**

![version](https://img.shields.io/badge/version-1.1.3-lightblue)
![node version](https://img.shields.io/badge/node-%3E%3D22.22.0-lightyellow)
![npm version](https://img.shields.io/badge/npm-%3E%3D10.9.3-pink)

> **_Links:_** 🌐 [Repository](https://github.com/arpadroid/signals) | 📝 [Changelog](CHANGELOG.md) | 🐛 [Issues](https://github.com/arpadroid/signals/issues) | 🤝 [Contributing](#contributing)

> Isomorphic pub/sub observer mixin for JavaScript and TypeScript projects. The package ships ES modules with TypeScript declarations for Node.js and browser use.

<details class="toc">
<summary><strong>📑 Table Of Contents</strong></summary>

- [Features](#-features)
- [Installation](#installation)
- [Quick Start](#-quick-start)
- [API Reference](#-api-reference)
- [Module Format and Types](#-module-format-and-types)
- [Development](#-development)
- [Arpadroid Ecosystem](#-arpadroid-ecosystem)
- [Contributing](#contributing)
- [License](#-license)

</details>

## ✨ Features

🔄 **Pub/Sub Pattern** - Lightweight subscribe, emit, and unsubscribe helpers<br>
🌍 **Isomorphic** - Runs in Node.js and browser environments<br>
⚡ **Simple API** - Adds observer methods directly to an existing object<br>
🎯 **Type Safe** - Preserves the concrete object type returned by `observerMixin`<br>
📦 **Focused Dependency** - Uses `@arpadroid/tools-iso` for its debounce utility<br>
🌳 **Tree-shakeable** - Side-effect-free ES modules with root and observer subpath exports

<div id="installation"></div>

## 📦 Installation

```bash
npm install @arpadroid/signals
```

Node.js 22.22 or newer and npm 10.9.3 or newer are supported for package installation and development.

## 🚀 Quick Start

### Basic Usage

```javascript
import { observerMixin } from '@arpadroid/signals';

class MyClass {
    constructor() {
        observerMixin(this);
    }

    doSomething() {
        this.signal('something-happened', { data: 'value' });
    }
}

const instance = new MyClass();

// Subscribe to signals
const unsubscribe = instance.on('something-happened', data => {
    console.log('Event received:', data);
});

instance.doSomething(); // Logs: Event received: { data: 'value' }

// Unsubscribe
unsubscribe();
```

The focused observer subpath exposes the same API:

```javascript
import { observerMixin, on, off, signal } from '@arpadroid/signals/observerTool';
```

### Multiple Subscribers

```javascript
const instance = new MyClass();

// Add multiple listeners
instance.on('data-changed', data => console.log('Listener 1:', data));
instance.on('data-changed', data => console.log('Listener 2:', data));

instance.signal('data-changed', { value: 42 });
// Logs:
// Listener 1: { value: 42 }
// Listener 2: { value: 42 }
```

### Track Unsubscribe Functions

```javascript
const instance = new MyClass();
const unsubscribes = [];

instance.on('event', callback, unsubscribes);

// Dispose every tracked subscription together.
unsubscribes.forEach(unsubscribe => unsubscribe());
```

## 📖 API Reference

### `observerMixin(instance)`

Adds observer functionality to an object instance. The returned value preserves the original object's type plus the observer methods.

**Parameters:**

- `instance` - The object to add observer capabilities to

**Returns:** The augmented instance

**Example:**

```javascript
const model = observerMixin({ name: 'Example' });
model.on('event', () => console.log(model.name));
```

### `on(signalName, callback, unsubscribes?)`

Subscribe to a signal.

**Parameters:**

- `signalName` (string) - The name of the signal to subscribe to
- `callback` (function) - The function to call when the signal is emitted
- `unsubscribes` (array, optional) - Array to track unsubscribe functions for cleanup

**Returns:** Function to unsubscribe from the signal

**Example:**

```javascript
const unsubscribe = instance.on('my-event', data => {
    console.log('Received:', data);
});

// Later...
unsubscribe();
```

### `signal(signalName, value, param1?, param2?)`

Emit a signal to all subscribers.

**Parameters:**

- `signalName` (string) - The name of the signal to emit
- `value` (any) - The primary data to send to subscribers
- `param1` (any, optional) - Additional parameter
- `param2` (any, optional) - Additional parameter

**Example:**

```javascript
instance.signal('data-updated', { id: 1, name: 'John' });
instance.signal('status-changed', 'active', previousStatus, timestamp);
```

### `off(signalName, callback)`

Unsubscribe from a signal.

**Parameters:**

- `signalName` (string) - The name of the signal
- `callback` (function) - The callback function to remove

**Example:**

```javascript
const handler = data => console.log(data);
instance.on('event', handler);

// Later...
instance.off('event', handler);
```

### `unsubscribe(signalName, callback)`

Returns an unsubscribe function for a specific signal and callback.

**Parameters:**

- `signalName` (string) - The name of the signal
- `callback` (function) - The callback function

**Returns:** Function to unsubscribe

**Example:**

```javascript
const handler = data => console.log(data);
const unsub = instance.unsubscribe('event', handler);

// Later...
unsub();
```

### Diagnostic and Placeholder Exports

The public module also exports `logSignals`, `_logSignals`, `reportSignals`, `dummySignal`, `dummyCallback`, `dummyUnsubscribe`, `dummyListener`, and `dummyOff`. The diagnostic exports support signal inspection, while the dummy exports provide placeholder methods for classes that are later augmented with the mixin.

The observer type declarations include `ObserverType`, `ObserverInstanceType`, `SignalType`, `SignalCallBackType`, `UnsubscribeType`, `ListenerType`, `OffType`, and `ObserverStoreType`.

## 🎯 Module Format and Types

The package is ESM-only (`"type": "module"`) and is available from both `@arpadroid/signals` and `@arpadroid/signals/observerTool`. TypeScript declarations resolve through the `exports` map.

There are no package initialization side effects, so bundlers can tree-shake unused exports. Runtime consumers install `@arpadroid/tools-iso` from the public npm registry; the development build uses `@arpadroid/module` locally in this monorepo checkout.

## 🧑‍💻 Development

```bash
npm ci
npm run clean
npm run build
npm run check:types
npm run lint
npm test
```

The `prepublishOnly` script runs clean, build, type-check, lint, and test gates against the installed release environment.

## 🌟 Arpadroid Ecosystem

This module is part of the @arpadroid ecosystem of packages:

### Core Modules

- **@arpadroid/tools** - JavaScript utility library with object, node, and HTML helpers
- **@arpadroid/module** - Build system and development toolkit

### UI & Component Libraries

- **@arpadroid/ui** - Core UI components and design system
- **@arpadroid/forms** - Advanced form components and validation
- **@arpadroid/lists** - Data list and table components
- **@arpadroid/navigation** - Navigation and routing components
- **@arpadroid/messages** - Notification and messaging components
- **@arpadroid/gallery** - Media gallery and image components

### Services & Infrastructure

- **@arpadroid/services** - Service layer and API utilities
- **@arpadroid/context** - State management and context providers
- **@arpadroid/resources** - Resource loading and management
- **@arpadroid/i18n** - Internationalization and localization

<div id="contributing"></div>

## 🤝 Contributing

This project has specific architectural goals. If you'd like to contribute:

1. **[Open an issue](https://github.com/arpadroid/signals/issues/new)** describing your proposal
2. Wait for maintainer feedback before coding
3. PRs without prior discussion may be closed

**[Bug reports](https://github.com/arpadroid/signals/issues/new)** are always welcome!

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.
