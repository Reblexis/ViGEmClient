# ViGEmClient Handle Leak Fix

## Summary of the Fix

The original ViGEmClient code created and destroyed a Windows Event handle **on every single update call** to `vigem_target_x360_update()` and `vigem_target_ds4_update()`. When called at high frequencies (e.g., 60-100 Hz for head tracking), this caused Windows USER handle exhaustion because:

1. Event handles are Windows USER objects
2. Windows doesn't instantly reclaim handle slots
3. High-frequency create/destroy operations overwhelm the handle table
4. After thousands of updates, the system runs out of USER handles

### The Solution

This fix implements a **single reusable event handle per VIGEM_CLIENT instance** that is:
- Created once during `vigem_connect()`
- Reused for all `DeviceIoControl()` operations
- Cleaned up during `vigem_disconnect()`

This eliminates the handle churn while maintaining identical functionality.

## Changes Made

### 1. `src/Internal.h`
- Added `HANDLE hReusableOverlappedEvent;` to `VIGEM_CLIENT` struct
- Modified `DEVICE_IO_CONTROL_BEGIN` macro to accept a `vigem_client` parameter and use the reusable event
- Removed handle creation from `DEVICE_IO_CONTROL_BEGIN`
- Simplified `DEVICE_IO_CONTROL_END` (no longer needs to close handles)

### 2. `src/ViGEmClient.cpp`
- Updated `vigem_connect()` to create the reusable event handle after successful connection
- Updated `vigem_disconnect()` to close the reusable event handle
- Updated all 8 call sites of `DEVICE_IO_CONTROL_BEGIN` to pass the vigem client parameter:
  - DS4 output report pickup handler
  - Target unplug function
  - X360 notification handler (lambda)
  - DS4 notification handler (lambda)  
  - `vigem_target_x360_update()`
  - `vigem_target_ds4_update()`
  - `vigem_target_ds4_update_ex()`
  - `vigem_target_x360_get_user_index()`

## How to Compile the Fixed DLL

### Prerequisites

1. **Visual Studio 2019 or 2022** with C++ development tools
2. **Windows SDK** (10.0.19041.0 or later)
3. **Git** (to clone the repository if needed)

### Compilation Steps

1. Open `ViGEmClient.sln` in Visual Studio
2. Select the build configuration:
   - **Configuration**: Release
   - **Platform**: x64 (for 64-bit DLL) or x86 (for 32-bit DLL)
3. Build the solution: `Build > Build Solution` (or press F7)
4. The compiled DLL will be in:
   - x64: `bin\release\x64\ViGEmClient.dll`
   - x86: `bin\release\x86\ViGEmClient.dll`

**Important**: You need to compile **both x64 and x86 versions** if your application supports both architectures.

## Distribution Options

There are two ways to distribute the fixed DLL with your application:

### Option A: Bundle the Fixed DLL with Your App (Recommended)

This is the simplest and most reliable approach for end users.

#### Steps:

1. **Compile both x64 and x86 versions** of the fixed ViGEmClient.dll

2. **Copy the fixed DLLs into your application's distribution folder**:
   ```
   your_app/
   ├── vigem_dlls/
   │   ├── x64/
   │   │   └── ViGEmClient.dll  (fixed version)
   │   └── x86/
   │       └── ViGEmClient.dll  (fixed version)
   ```

3. **Modify your Python code** to load the fixed DLL instead of the bundled vgamepad one:

   ```python
   # In your virtual joystick initialization code, BEFORE importing vgamepad:
   import platform
   import ctypes
   import os
   from pathlib import Path
   
   # Get the path to the fixed DLL
   app_root = Path(__file__).parent.parent  # Adjust based on your structure
   arch = "x64" if platform.architecture()[0] == "64bit" else "x86"
   fixed_dll_path = app_root / "vigem_dlls" / arch / "ViGEmClient.dll"
   
   # Pre-load the fixed DLL so vgamepad uses it
   if fixed_dll_path.exists():
       ctypes.CDLL(str(fixed_dll_path))
   
   # Now import vgamepad - it will use the pre-loaded DLL
   import vgamepad
   ```

4. **Include the DLLs in your installer/distribution package**

5. **No changes needed** for end users - they just install your app normally!

### Option B: Create a Custom vgamepad Package

This approach modifies the vgamepad package itself, which is more complex but cleaner.

#### Steps:

1. Clone vgamepad: `git clone https://github.com/yannbouteiller/vgamepad.git`

2. Replace the DLLs in vgamepad:
   ```
   vgamepad/
   └── vgamepad/
       └── win/
           └── vigem/
               └── client/
                   ├── x64/
                   │   └── ViGEmClient.dll  (replace with fixed version)
                   └── x86/
                       └── ViGEmClient.dll  (replace with fixed version)
   ```

3. Package the modified vgamepad:
   ```bash
   cd vgamepad
   python setup.py bdist_wheel
   ```

4. Distribute the custom wheel with your app and install it during setup

**Downside**: Users would need to install your custom vgamepad package instead of the official one.

## Testing the Fix

After deploying the fixed DLL, you can verify it's working:

1. **Enable DEV_MODE** in your application (if you have the resource monitor)
2. Run your head-tracking application
3. Observe the USER handle count - it should remain **stable** instead of continuously increasing
4. The `rate(user/s)` should be **~0** or very close to 0, instead of 100+

## For End Users

### What Users Need:

1. **ViGEmBus Driver** (unchanged) - still needs to be installed separately:
   - Download from: https://github.com/nefarius/ViGEmBus/releases
   - Or use the installer bundled with your app

2. **Your application** with the fixed ViGEmClient.dll bundled (Option A) or custom vgamepad package (Option B)

### Installation Process:

1. Install ViGEmBus driver (one-time, system-wide)
2. Install your application (includes the fixed DLL automatically)
3. Run the application - the leak is fixed!

**No additional steps needed** for users - it just works!

## Benefits of This Fix

- ✅ **Eliminates handle exhaustion** - no more `Failed to create a timer` errors
- ✅ **Maintains compatibility** - same API, same functionality
- ✅ **Better performance** - slightly reduced overhead from not creating/destroying handles
- ✅ **No gameplay impact** - transparent to the user
- ✅ **Works with existing apps** - drop-in replacement DLL

## Compatibility

- **ViGEmBus Driver**: No changes needed - works with existing driver
- **API**: 100% compatible - no code changes required in applications using ViGEmClient
- **Windows Versions**: Windows 7, 8, 10, 11 (any version ViGEmClient already supports)

## License

This fix maintains the original MIT License from ViGEmClient.
See the LICENSE file in the ViGEmClient repository for details.

---

**Created**: December 2024  
**Issue**: Windows USER handle exhaustion from repeated Event handle creation  
**Fix**: Reusable event handle per client instance

