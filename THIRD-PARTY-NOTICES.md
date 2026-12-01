# Third-party notices

FanControl.LianLi is an unofficial community plugin. The plugin source is under the [MIT license](LICENSE), copyright (c) 2026 Lewis Gibson. The FanControl application and its plugin contract are covered by the separate [Fan Control License Agreement](https://github.com/Rem0o/FanControl.Releases/blob/master/LICENSE). The host supplies the contract and Windows supplies the system libraries at runtime.

The Lighting DLL embeds the plugin license and these notices. See the [license and provenance review](docs/license-and-provenance.md) for the scope of the source and asset review.

## Protocol references

- [lian-li-linux at 5eb2ff7](https://github.com/sgtaziz/lian-li-linux/tree/5eb2ff70f20aa04b203bb6aa98880c32ef534cba) documents wireless discovery, pairing, RGB and LCD packets. The plugin uses those formats and LCD calibration in its Windows implementation. Its source contains no bundled Rust crate or Linux kernel component.
- [TinyUZ at 1d74ffa](https://github.com/sisong/tinyuz/tree/1d74ffa4d453796df352df470733f45dfa099bb1) defines the format used by the managed RGB encoder. The plugin ships without the TinyUZ library or CLI.
- The upstream plugin credits [uni-sync](https://github.com/EightB1ts/uni-sync) by Cameron Halter (MIT), [EightB1ts/FanControl.LianLi](https://github.com/EightB1ts/FanControl.LianLi) (LGPL-2.1) and [liquidctl's Lian Li UNI driver](https://github.com/liquidctl/liquidctl/blob/main/liquidctl/driver/lianli_uni.py) (GPL-3.0-or-later) for protocol information. It also documents observations from L-Connect. See the [protocol notes](docs/protocol.md#sources).

The plugin draws LCD artwork with Windows system libraries. Personal images, lighting profiles and optional local font caches belong to the user's setup.

## lian-li-linux license

```text
MIT License

Copyright (c) 2026 sgtaziz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## TinyUZ license

```text
MIT License

Copyright (c) 2012-2022 housisong

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
