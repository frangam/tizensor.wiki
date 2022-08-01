# LIBLEMQHTTP
This is a C++ static library project for wearable devices with Tizen OS to easily and not repeat code for collecting, transferring and recording data of all its available sensors (accelerometer, gyroscope, heart rate, GPS, step counter, atmospheric pressure, ambient light, linear acceleration and gravity) via Bluetooth ([GATT characteristics](https://web.archive.org/web/20170711062347/https://www.bluetooth.com/specifications/gatt/characteristics) and [GATT services](https://web.archive.org/web/20170711074819/https://www.bluetooth.com/specifications/gatt/services)), HTTP.

Use this library for [Tizen Native applications](https://docs.tizen.org/application/native/) (C++ projects).

## Release
Download the current release of this C++ library (".a" file extension): [LIBLEMQHTTP.a](https://github.com/frangam/tizensor/releases)

## Requirements:
### Tizen IDE
- To develop for Tizen wearables and use this library, you must to [Download Tizen IDE](https://developer.tizen.org)

## How to use
- Create a new [Tizen Native application project](https://docs.tizen.org/application/native/tutorials/process/creating-app-project/)
- Copy [LIBLEMQHTTP.a](https://github.com/frangam/tizensor/releases) file to your project into "lib" folder.
- Include the path in the project menu: Tizen C++ Linker > Miscellaneous -> Other objects: "${workspace_loc:/${Your_Tizen_Project_Name}/lib/LIBLEMQHTTP.a}"

