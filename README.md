# FanControl.LianLi

I extended [Lewis Gibson's FanControl.LianLi plugin](https://github.com/lewisgibson/FanControl.LianLi) for my own PC so I could set up my TL Wireless fans and LCD alongside my fan curves in [FanControl](https://getfancontrol.com/). The source is here if you'd like to try it. This is an unofficial fork. I don't plan to publish releases or provide regular updates or ongoing support for now.

## What the fork adds

The [feature branch](https://github.com/fidiiioo/FanControl.LianLi/tree/feature/native-lian-li-control) adds an editor to the Lighting build.

- [RGB](https://github.com/fidiiioo/FanControl.LianLi/blob/feature/native-lian-li-control/docs/native-tl-wireless-rgb.md) lets you preview, save and share lighting profiles for supported TL Wireless groups or import an existing L-Connect look.
- [LCD](https://github.com/fidiiioo/FanControl.LianLi/blob/feature/native-lian-li-control/docs/tl-wireless-lcd.md) lets you choose FanControl readings, a clock or a still image for supported TL Wireless LCD panels connected over USB.
- [Wireless devices](https://github.com/fidiiioo/FanControl.LianLi/blob/feature/native-lian-li-control/docs/wireless-management.md) lets you inspect, name and identify groups and manage pairing, channels and group locks on supported setups.

The original contribution and maintainer's feedback are in [upstream PR #49](https://github.com/lewisgibson/FanControl.LianLi/pull/49). The proposed changes to the plugin API are in [FanControl issue #4290](https://github.com/Rem0o/FanControl.Releases/issues/4290).

## Try it

This fork has no release downloads. To try the editor, use Windows, the .NET 9 SDK and your own [FanControl installation](https://getfancontrol.com/). In PowerShell, replace the example path with the location of `FanControl.Plugins.dll` in that installation.

```powershell
git clone --branch feature/native-lian-li-control https://github.com/fidiiioo/FanControl.LianLi.git
cd FanControl.LianLi
$env:FanControlPluginsPath = 'C:\path\to\FanControl\FanControl.Plugins.dll'
dotnet build src/FanControl.LianLi/FanControl.LianLi.csproj -c Release -p:EnableLighting=true -p:AssemblyName=FanControl.LianLi-Lighting -o artifacts/lighting
```

Install only `artifacts/lighting/FanControl.LianLi-Lighting.dll` via **Install plugin** in FanControl. Then choose **Lian Li RGB & LCD** from the desktop menu or press **Ctrl+Shift+F9** with the main window focused.

The original plugin's Standard, ARGB and Lighting downloads and installation instructions are available [upstream](https://github.com/lewisgibson/FanControl.LianLi#install).

## Compatibility

The plugin requires FanControl V245 or newer. Installing it on an older version can prevent FanControl from loading its other sensors. The editor and access to additional LCD sensors use unofficial FanControl hooks. Earlier builds were checked with FanControl V285 and V286, and host updates can break those hooks. Physical pairing across receiver generations, multiple dongles and suspend/resume have limited hardware validation. Firmware updates still use L-Connect.

Use one controller app at a time. Before a heavy workload, check that every fan and pump responds as expected and monitor RPM and temperatures after switching or resuming. Keep a working cooling setup you can switch back to.

The plugin is [MIT-licensed](LICENSE). See the [third-party notices](https://github.com/fidiiioo/FanControl.LianLi/blob/feature/native-lian-li-control/THIRD-PARTY-NOTICES.md) for credits and the separate FanControl license.
