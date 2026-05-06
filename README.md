# Device Plugin for NativePHP Mobile

Device hardware operations including vibration, flashlight, device info, and battery status.

## Overview

The Device API provides access to device hardware features and information.

## Installation

```bash
composer require nativephp/mobile-device
```

## Usage

### PHP (Livewire/Blade)

```php
use Native\Mobile\Facades\Device;

// Vibrate the device
Device::vibrate();

// Toggle flashlight
$result = Device::toggleFlashlight();
// Returns: ['success' => true, 'state' => true|false]

// Get device ID
$result = Device::getId();
// Returns: ['id' => 'unique-device-id']

// Get device info
$result = Device::getInfo();
// Returns: ['info' => '{"name":"iPhone","model":"iPhone","platform":"ios",...}']

// Get battery info
$result = Device::getBatteryInfo();
// Returns: ['info' => '{"batteryLevel":0.85,"isCharging":false}']

// Get device date/time
$result = Device::getDateTime();
// Returns: ['info' => '{"dateTime":"2026-05-06T14:32:11-05:00","timestamp":1746559931,"timezone":"America/New_York","timezoneOffset":-300}']
```

### JavaScript (Vue/React/Inertia)

```js
import { Device } from '#nativephp';

// Vibrate the device
await Device.vibrate();

// Toggle flashlight
const flashResult = await Device.toggleFlashlight();
console.log('Flashlight state:', flashResult.state);

// Get device ID
const idResult = await Device.getId();
console.log('Device ID:', idResult.id);

// Get device info
const infoResult = await Device.getInfo();
const info = JSON.parse(infoResult.info);
console.log('Platform:', info.platform);

// Get battery info
const batteryResult = await Device.getBatteryInfo();
const battery = JSON.parse(batteryResult.info);
console.log('Battery level:', battery.batteryLevel * 100 + '%');

// Get device date/time
const dateTimeResult = await Device.getDateTime();
const dateTime = JSON.parse(dateTimeResult.info);
console.log('Device time:', dateTime.dateTime, '(', dateTime.timezone, ')');
```

## Methods

### `vibrate(): array`

Vibrate the device.

**Returns:** `{ success: true }`

### `toggleFlashlight(): array`

Toggle the device flashlight on/off.

**Returns:** `{ success: boolean, state: boolean }`

### `getId(): array`

Get the unique device identifier.

**Returns:** `{ id: string }`

- iOS: Uses `identifierForVendor` UUID
- Android: Uses `ANDROID_ID`

### `getInfo(): array`

Get detailed device information.

**Returns:** `{ info: string }` (JSON string)

Device info includes:
- `name` - Device name
- `model` - Device model
- `platform` - "ios" or "android"
- `operatingSystem` - OS name
- `osVersion` - OS version string
- `manufacturer` - Device manufacturer
- `language` - Device language as BCP 47 tag (e.g. "en-US")
- `isVirtual` - Whether running in simulator/emulator
- `memUsed` - Memory usage in bytes
- `webViewVersion` - WebView version

### `getBatteryInfo(): array`

Get battery level and charging status.

**Returns:** `{ info: string }` (JSON string)

Battery info includes:
- `batteryLevel` - Battery level from 0.0 to 1.0
- `isCharging` - Whether device is charging

### `getDateTime(): array`

Get the current date, time, and timezone reported by the device's operating system.

**Returns:** `{ info: string }` (JSON string)

Date/time info includes:
- `dateTime` - Current date/time as an ISO-8601 string with timezone offset (e.g. `"2026-05-06T14:32:11-05:00"`)
- `timestamp` - Unix timestamp in seconds
- `timezone` - IANA timezone identifier (e.g. `"America/New_York"`)
- `timezoneOffset` - Offset from UTC in minutes (e.g. `-300` for EST)

Useful when you need the device's system time/timezone rather than the WebView's `Date()`, which can be affected by JavaScript-level overrides.

## Permissions

### Android
- `android.permission.VIBRATE` - For vibration
- `android.permission.FLASHLIGHT` - For flashlight control

### iOS
No special permissions required.
