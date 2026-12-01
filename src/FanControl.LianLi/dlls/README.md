# FanControl plugin contract

Use `FanControl.Plugins.dll` from your own FanControl installation as the compile-time reference. Set its full path in the PowerShell session before building or testing.

```powershell
$env:FanControlPluginsPath = 'C:\path\to\FanControl\FanControl.Plugins.dll'
./build.ps1
```

FanControl supplies the DLL at runtime. The plugin build uses `Private=false`, so its output excludes the contract. The tests use a local copy. The FanControl application and contract are covered by the [Fan Control License Agreement](https://github.com/Rem0o/FanControl.Releases/blob/master/LICENSE). The [official plugin guide](https://github.com/Rem0o/FanControl.Releases/wiki/Plugins) describes the assembly and public API.

The plugin uses `IPlugin3` and `IPluginControlSensor2`, which require FanControl V245 or newer. Keep the reference compatible with the FanControl versions you intend to run.
