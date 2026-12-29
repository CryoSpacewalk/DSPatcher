# DSPatcher

Patches BYOND's `dreamseeker.exe` so that it loads `hourai.dll` at startup, by adding an import of `_ExportFunc@0` from that DLL. It keeps a `.bak` copy and offers to delete it afterwards. `hourai.dll` is not part of this repository.

Drag `dreamseeker.exe` onto `DSPatcher.exe`, or run it without arguments to patch the installed BYOND.

## Building

Open `DSPatcher/DSPatcher.vcxproj` in Visual Studio 2022 with the C++ desktop tools and build `Release | Win32`, or run this from a Developer Command Prompt:

```bat
msbuild DSPatcher\DSPatcher.vcxproj /p:Configuration=Release /p:Platform=Win32
```

The result is `DSPatcher\Release\DSPatcher.exe`.

## Origin

DSPatcher was written by Lyut as part of [Lyut/BYONDHook](https://github.com/Lyut/BYONDHook) (MIT, see LICENSE). This history keeps only the DSPatcher parts of that repository, up to its commit `1ee3c73`, followed by the changes that lead to the `DSPatcher.exe` built on 2025-05-13. Commit hashes mentioned in messages refer to the original repository.

Built with MSVC 14.43, this source reproduces that exe byte for byte, apart from the build date and debug IDs that the linker generates on every build.

The `PEFile` class is by MohammadHi of Team AT4RE (2008).
