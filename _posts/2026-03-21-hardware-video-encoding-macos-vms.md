---
title: Hardware Video Encoding in macOS VMs on Apple Silicon
---

# Hardware Video Encoding in macOS VMs on Apple Silicon

VideoToolbox inside a Virtualization.framework VM falls back to software encoders. The host's Apple Video Encoder (AVE) sits idle. Here's how to enable paravirtualized hardware encoding for H.264, HEVC, and ProRes.

Two VMs running simultaneously on a MacBook Air M4 (16 GB), accessed via RustDesk from an iPad Pro 12.9":

![MacBook Air M4 host -- Activity Monitor showing two VM service processes](/assets/avm-host.png)
*Host: two VMs running simultaneously, streamed via AV1*

![Desirable Clam VM -- OpenClaw control panel](/assets/avm-desirable-clam.png)
*Guest "Desirable Clam" running OpenClaw, streamed via H.265*

![Serious Barracuda VM -- YouTube in Safari](/assets/avm-serious-barracuda.png)
*Guest "Serious Barracuda" playing YouTube, streamed via H.265*

## The Problem

`VTCopyVideoEncoderList` inside a macOS VM shows only software encoders:

```
H264: com.apple.videotoolbox.videoencoder.h264       (SW)
HEVC: com.apple.videotoolbox.videoencoder.hevc.vcp   (SW)
```

The host has dedicated encoding hardware, but there's no public API to expose it to the guest. Apple's own tools use this capability -- the APIs exist, they're just private.

## Finding the Private APIs

Dump exports from the Virtualization framework:

```bash
dyld_info -exports /System/Library/Frameworks/Virtualization.framework/Virtualization \
  | grep -i 'accel\|videotoolbox\|scaler'
```

Three private classes:

```
_VZMacVideoToolboxDeviceConfiguration
_VZMacScalerAcceleratorDeviceConfiguration
_VZMacNeuralEngineDeviceConfiguration
```

All subclasses of `_VZAcceleratorDeviceConfiguration`, set on `VZVirtualMachineConfiguration` via a private `_acceleratorDevices` property (an `NSArray`, accessed through KVC).

These correspond to two guest-side IOKit drivers:

- **`AppleVideoToolboxParavirtualizationDriver`** -- proxies VTCompressionSession calls to the host's hardware encoder
- **`AppleM2ScalerParavirtDriver`** -- proxies hardware pixel format conversion and scaling

## Attaching the Devices

```swift
let classes = ["_VZMacVideoToolboxDeviceConfiguration",
               "_VZMacScalerAcceleratorDeviceConfiguration"]
let accels = classes.compactMap { NSClassFromString($0) as? NSObject.Type }.map { $0.init() }
if !accels.isEmpty {
    vz.setValue(accels, forKey: "_acceleratorDevices")
}
```

## The Entitlement Wall

The code above validates fine, but `vm.start()` fails:

```
Failed to start VM: Internal Virtualization error.
```

The Virtualization.framework XPC service checks for specific entitlements. Extract them:

```bash
strings /System/Library/Frameworks/Virtualization.framework/Versions/A/XPCServices/\
com.apple.Virtualization.VirtualMachine.xpc/Contents/MacOS/* \
  | grep -i 'entitlement\|virtualization\.avp\|private\.virtual'
```

Required entitlements:

| Entitlement | Purpose |
|---|---|
| `com.apple.security.virtualization` | Base Virtualization.framework access |
| `com.apple.private.virtualization` | Access to restricted VM device types |
| `com.apple.virtualization.avp.videotoolbox` | VideoToolbox paravirt encoder |
| `com.apple.virtualization.avp.AppleM2ScalerDevice` | Hardware scaler/pixel converter |

## The AMFI Problem

Adding these entitlements and re-signing with `codesign` gets the binary killed on launch (SIGKILL). AMFI enforces entitlement restrictions -- entitlements containing `private` or Apple-internal prefixes are restricted to Apple-signed binaries.

## Getting Past AMFI

### 1. Relax SIP debug restriction (one-time, from Recovery)

```bash
csrutil enable --without debug
```

Keeps SIP fully enabled except for the debug component, which controls AMFI policy exemptions for binaries with restricted (Apple-private) entitlements.

### 2. Register an AMFI exemption

[`amfree`](https://github.com/retX0/amfree) registers CDHash-based AMFI exemptions for binaries in a specific directory:

```bash
brew install retX0/tap/amfree
sudo amfree --path /path/to/avm/
```

Must be re-run after every rebuild (CDHash changes).

### 3. Sign with entitlements

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.virtualization</key>
    <true/>
    <key>com.apple.private.virtualization</key>
    <true/>
    <key>com.apple.virtualization.avp.videotoolbox</key>
    <true/>
    <key>com.apple.virtualization.avp.AppleM2ScalerDevice</key>
    <true/>
</dict>
</plist>
```

```bash
codesign --force --sign - --entitlements avm.entitlements avm
```

## Verification

Inside the guest:

```bash
ioreg -r -c AppleVideoToolboxParavirtualizationDriver
```

```
+-o AppleVideoToolboxParavirtualizationDriver
  <class AppleVideoToolboxParavirtualizationDriver,
   registered, matched, active, retain 11>
```

`VTCopyVideoEncoderList` now shows hardware encoders:

```
H.264: paravirtualized:com.apple.videotoolbox.videoencoder.ave.avc    HW=true
HEVC:  paravirtualized:com.apple.videotoolbox.videoencoder.ave.hevc   HW=true
ProRes 422:  paravirtualized:AppleProRes422Encoder - HW               HW=true
ProRes 4444: paravirtualized:AppleProRes4444Encoder - HW              HW=true
JPEG:  paravirtualized:JPEG Video Encoder                             HW=true
```

## Reference

### Private Classes

| Class | Purpose |
|---|---|
| `_VZMacVideoToolboxDeviceConfiguration` | VideoToolbox paravirt encoder device |
| `_VZMacScalerAcceleratorDeviceConfiguration` | M2Scaler pixel conversion device |
| `_VZMacNeuralEngineDeviceConfiguration` | ANE device (unused here) |
| `_VZAcceleratorDeviceConfiguration` | Abstract base class |

### Private KVC Property

`_acceleratorDevices` on `VZVirtualMachineConfiguration` -- `NSArray` of `_VZAcceleratorDeviceConfiguration` instances.

### Guest IOKit Drivers

| Driver | Bundle ID |
|---|---|
| `AppleVideoToolboxParavirtualizationDriver` | `com.apple.driver.AppleVideoToolboxParavirtualization` |
| `AppleM2ScalerParavirtDriver` | `com.apple.driver.AppleM2ScalerParavirt` |

## Caveats

- **Private API.** Accessed via `NSClassFromString` and KVC.
- **SIP modification required.** `csrutil enable --without debug` requires a one-time boot into Recovery.
- **Re-run amfree after rebuilds.** The AMFI exemption is CDHash-based.
- **Tested on** M4 Mac, macOS Tahoe host and guest. The APIs appear to have been present since at least Ventura.

## Update: Other Private AVP Devices

The Virtualization.framework XPC service (AVP = Apple Virtualization Platform) gates access to private paravirt devices through individual `com.apple.virtualization.avp.*` entitlements. Beyond VideoToolbox and M2Scaler, these private devices are also present:

| Entitlement | Device |
|---|---|
| `com.apple.virtualization.avp.neural-engine-device` | Apple Neural Engine (ANE) |
| `com.apple.virtualization.avp.fairplay-device` | FairPlay DRM |
| `com.apple.virtualization.avp.biometric-device` | Touch ID / biometrics |
| `com.apple.virtualization.avp.hid-touch-screen` | Touch screen input |
| `com.apple.virtualization.avp.hid-bridge` | HID bridge |
| `com.apple.virtualization.avp.power-source-device` | Power source |
| `com.apple.virtualization.avp.usb-device-controller` | USB device controller |
| `com.apple.virtualization.avp.configuration-registers` | Configuration registers |
| `com.apple.virtualization.avp.ctrr-device` | CTRR device |

The Neural Engine device (`_VZMacNeuralEngineDeviceConfiguration`) has a corresponding guest-side kext `AppleVirtIONeuralEngineDevice.kext` that ships with macOS. I haven't been able to get it working yet -- the configuration is accepted and the VM starts, but the ANE driver never loads in the guest. The class has a unique `_signatureMismatchAllowed` property that the other accelerator configs lack, but setting it to `true` causes `vm.start()` to fail with an internal error.

---

With this in place, you have a fully hardware-accelerated macOS desktop environment running inside a VM -- a jail for your AI agents or OpenClaw shenanigans. Enjoy!

The API discovery and implementation were done with [Claude Code](https://claude.com/claude-code) under my supervision. The source is at [github.com/catinthesack/avm](https://github.com/catinthesack/avm).
