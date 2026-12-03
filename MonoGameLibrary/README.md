# MonoGameLibrary

A reusable MonoGame DesktopGL library targeting .NET 10. It provides scenes,
input, audio, sprites, tilemaps, watched shader materials, and a Debug ImGui
inspector.

This directory contains the library, its GPU tests, shader fixtures, and build
configuration. It can be copied into a separate repository without the DUI
game or its assets. Applications reference `MonoGameLibrary.csproj`.

## Build

From this directory, build the library with the .NET 10 SDK:

```sh
dotnet build MonoGameLibrary.csproj
```

Build the library and tests together with:

```sh
dotnet build MonoGameLibrary.slnx
```

## GPU tests

Run the executable test suite in Debug:

```sh
dotnet run --project Tests
```

The test project builds its own shader fixtures with MGCB and loads them from
its output directory. It does not need a content-directory argument or a build
of a consuming game. Its local tool manifest pins MGCB; the content build task
restores that tool automatically.

The suite opens a window and requires a graphics device. Compiling shaders on
macOS/Linux requires Wine configured for MonoGame MGFXC, including
`MGFXC_WINE_PATH`. On Linux without a sound device, use `ALSOFT_DRIVERS=null`.
Release builds cannot run the shader reload tests because reloading and the
inspector are Debug features.

The tests cover shader replacement, scalar/vector/texture preservation,
recovery after invalid XNB content, changed parameter interfaces, independent
material ownership, ImGui rendering, texture binding reuse, and disposal.
