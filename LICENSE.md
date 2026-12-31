# License

Copyright (c) 2026 ZloiKILLER. All rights reserved, except as the license grants.

This port (the Android app, the `.apk` files published in this repository's Releases) is licensed under the
**PolyForm Strict License 1.0.0**, whose text follows below. In short: you may download it and play it for your own, noncommercial use.
You may not change it, publish it, share it, host it or build anything on it without the author's permission.

## Asking for permission

Ask in the [Discussions](https://github.com/ZloiKILLER/nfshp2-port-win/discussions) of the Windows port. Say who you are, what you want
to do with the port and where it will be published. Permission counts only when it is given there by the author, in writing.

**Commercial use** needs a separate agreement with the author, made before any use. Commercial use includes, among other things: selling
the port or anything built on it, paid access or subscriptions, advertising, donation or sponsorship buttons and banners, and putting the
port on a website, in a launcher, in an app store or in any other product that brings in money.

## What these terms do not cover

- **The game.** Need for Speed: Hot Pursuit 2, its program and assets belong to Electronic Arts. The port's license gives no rights
  to them. Need for Speed and Hot Pursuit are trademarks of Electronic Arts. This project is not affiliated with Electronic Arts.
- **Other people's work** in the app keeps its own license:
  - SMAA by Jorge Jimenez and others, MIT license (below);
  - RCAS, the sharpening of AMD's FidelityFX Super Resolution 1, MIT license (below);
  - the gamepads' button icons by Aero_, from NFS-XtendedInput, MIT license (below);
  - the PS2's float arithmetic, after PCSX2's (`pcsx2/PS2Float.cpp`, Copyright (c) 2002-2024 PCSX2 Dev Team),
    [GPL-3.0 or later](https://www.gnu.org/licenses/gpl-3.0.html);
  - the sound chip's effect presets, from ps2sdk's freesd,
    [Academic Free License 2.0](https://github.com/ps2dev/ps2sdk/blob/master/LICENSE);
  - [SDL3](https://github.com/libsdl-org/SDL), zlib license;
  - Roboto Flex, the launcher's font, [SIL Open Font License 1.1](https://openfontlicense.org) (its text is inside the app, `assets/launcher/OFL.txt`);
  - the C++ library of the Android NDK (LLVM's libc++), [Apache License 2.0 with LLVM exceptions](https://llvm.org/LICENSE.txt), and
    the Kotlin standard library, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
  - the Rust packages in the launcher's mod installer, under the MIT license, the Apache License 2.0, the zlib and BSD licenses:
    [LICENSES.md](https://github.com/ZloiKILLER/nfshp2-moddingtool/blob/main/LICENSES.md) of the NFSHP2 Modding Tool lists them, `libc` aside.
- **Patches and mods by other authors** that the port applies are theirs (see Credits in [README.md](README.md)).

---

The text below is the PolyForm Strict License 1.0.0 exactly as published at polyformproject.org. In it, the licensor is
ZloiKILLER and the software is this port.

---

# PolyForm Strict License 1.0.0

<https://polyformproject.org/licenses/strict/1.0.0>

## Acceptance

In order to get any license under these terms, you must agree to them as both strict obligations and conditions to all your licenses.

## Copyright License

The licensor grants you a copyright license for the software to do everything you might do with the software that would otherwise infringe the licensor's copyright in it for any permitted purpose, other than distributing the software or making changes or new works based on the software.

## Patent License

The licensor grants you a patent license for the software that covers patent claims the licensor can license, or becomes able to license, that you would infringe by using the software.

## Noncommercial Purposes

Any noncommercial purpose is a permitted purpose.

## Personal Uses

Personal use for research, experiment, and testing for the benefit of public knowledge, personal study, private entertainment, hobby projects, amateur pursuits, or religious observance, without any anticipated commercial application, is use for a permitted purpose.

## Noncommercial Organizations

Use by any charitable organization, educational institution, public research organization, public safety or health organization, environmental protection organization, or government institution is use for a permitted purpose regardless of the source of funding or obligations resulting from the funding.

## Fair Use

You may have "fair use" rights for the software under the law. These terms do not limit them.

## No Other Rights

These terms do not allow you to sublicense or transfer any of your licenses to anyone else, or prevent the licensor from granting licenses to anyone else.  These terms do not imply any other licenses.

## Patent Defense

If you make any written claim that the software infringes or contributes to infringement of any patent, your patent license for the software granted under these terms ends immediately. If your company makes such a claim, your patent license ends immediately for work on behalf of your company.

## Violations

The first time you are notified in writing that you have violated any of these terms, or done anything with the software not covered by your licenses, your licenses can nonetheless continue if you come into full compliance with these terms, and take practical steps to correct past violations, within 32 days of receiving notice.  Otherwise, all your licenses end immediately.

## No Liability

***As far as the law allows, the software comes as is, without any warranty or condition, and the licensor will not be liable to you for any damages arising out of these terms or the use or nature of the software, under any kind of legal claim.***

## Definitions

The **licensor** is the individual or entity offering these terms, and the **software** is the software the licensor makes available under these terms.

**You** refers to the individual or entity agreeing to these terms.

**Your company** is any legal entity, sole proprietorship, or other kind of organization that you work for, plus all organizations that have control over, are under the control of, or are under common control with that organization.  **Control** means ownership of substantially all the assets of an entity, or the power to direct its management and policies by vote, contract, or otherwise.  Control can be direct or indirect.

**Your licenses** are all the licenses granted to you for the software under these terms.

**Use** means anything you do with the software requiring one of your licenses.

---

# Notices of other people's work

## SMAA

    Copyright (C) 2013 Jorge Jimenez (jorge@iryoku.com)
    Copyright (C) 2013 Jose I. Echevarria (joseignacioechevarria@gmail.com)
    Copyright (C) 2013 Belen Masia (bmasia@unizar.es)
    Copyright (C) 2013 Fernando Navarro (fernandn@microsoft.com)
    Copyright (C) 2013 Diego Gutierrez (diegog@unizar.es)

    Permission is hereby granted, free of charge, to any person obtaining a copy
    this software and associated documentation files (the "Software"), to deal in
    the Software without restriction, including without limitation the rights to
    use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
    the Software, and to permit persons to whom the Software is furnished to do so,
    subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software. As clarification, there is no
    requirement that the copyright notice and permission be included in binary
    distributions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
    FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
    COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
    IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
    CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## RCAS (AMD FidelityFX Super Resolution 1)

    Copyright (c) 2021 Advanced Micro Devices, Inc. All rights reserved.

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in
    all copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
    THE SOFTWARE.

## Button icons (NFS-XtendedInput)

    MIT License

    Copyright (c) 2022–2023 Lovro Pleše
    Copyright (c) 2023 Berkay Yiğit <mail@berkay.link>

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
