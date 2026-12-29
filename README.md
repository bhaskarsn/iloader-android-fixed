# iloader for Android (unofficial)

**Sideload IPAs to an iPad straight from an Android phone. No PC, no usbmuxd to set up.**

Tested and working on real hardware:

| | Device | OS |
|---|---|---|
| Host | iQOO Z9 | Android 16 |
| Target | iPad (11th generation) | iPadOS 27.3.1 |

Other devices may work, but are untested.

## You need

- An Android phone with USB OTG support (arm64)
- An OTG adapter and a USB **data** cable
- An Apple ID with two-factor authentication
- The `.ipa` file you want to install

## Steps

1. Download the APK from [Releases](../../releases) and install it.
2. Open iloader and **sign in** with your Apple ID. Enter the 2FA code.
3. Connect the OTG adapter to the phone, then connect the iPad. Keep the iPad **unlocked**.
4. On the phone, tap **OK** on "Allow iloader to access iPad?".
   Android may also mention audio capture. This is its warning for this USB device.
5. On the iPad, tap **Trust** and enter your passcode.
6. In iloader, tap **Refresh**. Your iPad and its iPadOS version appear.
7. Tap the iPad to select it. It shows **Selected**.
8. Tap **Import IPA**, pick your file and wait for it to install.

**No device found?** Unlock the iPad, unplug and reconnect, tap **Refresh**, and try another data cable.

## First launch on the iPad

- **Settings → General → VPN & Device Management:** trust your Apple ID.
- **Settings → Privacy & Security → Developer Mode:** turn it on and restart.

## Free Apple ID limits

- Apps expire after **7 days**. Install the same IPA again, over the app, to keep its data.
- About **3** sideloaded apps can be active at once.

## Your account

- This is an unofficial build. Use it at your own risk, preferably with a spare Apple ID.
- A third-party anisette server is used during sign-in.
- Apple can change sign-in at any time and break this app.

## Fixed in this version

- Double slash in the anisette server address
- Apple's December 2026 sign-in change
- Freeze after entering the 2FA code

## Credits

Unofficial modified version of [iloader](https://github.com/nab138/iloader) by nab138, via [iloader-android](https://github.com/nonenovus-dot/iloader-android). Not affiliated with or endorsed by the original author. See `LICENSE` and `LICENSE-BRANDING`.
