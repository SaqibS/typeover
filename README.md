# TypeOver

Use your Windows PC keyboard to type on your phone over Bluetooth. No phone app required.

![Illustration of a laptop and a phone, with keycaps spelling "Hello" flowing from the laptop to the phone's notes app.](typeover.png)

[Download the latest release](https://github.com/SaqibS/typeover/releases/latest)

For Windows 11. Download `TypeOver.exe` under Assets.

TypeOver makes your PC appear as a Bluetooth keyboard. Pair your phone once, press Enter to start typing, and press Escape when you're done.

## Why I Built This

I type much faster on a physical keyboard than on my phone. I often have my laptop with me, so TypeOver turns it into a Bluetooth keyboard without requiring an app on the phone.

For example, I can fill in a form on my phone using my laptop's keyboard, without moving the form to my laptop.

## Get Started

1. On your Windows PC, download `TypeOver.exe` from the [latest release](https://github.com/SaqibS/typeover/releases/latest).
2. Enable Bluetooth on your PC and phone, then start TypeOver.
3. Wait for the message `Advertising as <PC name>. Pair from your phone.`
4. Open your phone's Bluetooth settings and pair with your PC. Complete any pairing prompts shown by Windows or the phone.
5. Once the phone is ready to receive keystrokes, TypeOver displays `Click or press Enter to type to phone. Press Ctrl+V to paste.`
6. Open a text field on your phone. In TypeOver, click the button or press Enter to begin typing, or press Ctrl+V to paste the Windows clipboard without starting typing mode.
7. Press Escape to stop. Switching away from TypeOver also stops capture and returns keyboard control to your PC.

Keep TypeOver focused while typing. Closing the app stops Bluetooth advertising.

## Pasting from the Clipboard

With your phone connected and TypeOver focused, press Ctrl+V to send Windows clipboard text as keystrokes. This works in both ready and typing modes.

Keep TypeOver focused until the paste finishes. Press Escape or click the button to cancel. Switching away or disconnecting the phone also stops pasting and typing. Other keystrokes are ignored during a paste.

Clipboard paste supports common characters using a US keyboard layout. Unsupported characters such as emoji or accented letters are rejected rather than partially pasted.

Pasting text containing tabs or line breaks may move between fields or submit a form, depending on the phone app.

## Supported Keys and Limitations

* Your PC's Bluetooth adapter must support Bluetooth Low Energy advertising, and your phone must support Bluetooth keyboards.
* You can use letters, numbers, common punctuation, arrow and navigation keys, F1-F12, and the numeric keypad.
* Ctrl, Shift, Alt, and Windows keys are supported. What shortcuts do depends on your phone and the app you're using.
* Ctrl+V is reserved for pasting the Windows clipboard and is not sent to the phone.
* Esc is reserved for stopping capture and is not sent to the phone.
* Windows may intercept system shortcuts before TypeOver can handle them.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/SaqibS/typeover/issues). For bugs, please provide as much detail as possible, including your Windows version, phone model and OS version.

Using TypeOver? I'd love to hear how it's working for you. Email [me@saqibshaikh.com](mailto:me@saqibshaikh.com).

## Development

TypeOver is built in C# with .NET and WPF. It uses the Windows GATT APIs to advertise a Bluetooth Low Energy HID keyboard and send key presses and releases as HID reports. The phone uses its built-in Bluetooth keyboard support, so no companion app is needed.

To build and run from source, install the .NET 11 SDK on Windows, clone this repository, and run:

```powershell
cd TypeOver
dotnet build
dotnet run
```

Run the unit tests from the `Tests` directory:

```powershell
dotnet test
```

The tests use an in-memory sender. They do not access Bluetooth or send keys to a phone.

Publish a release from the `TypeOver` directory:

```powershell
dotnet publish --arch x64 -p:Version=<version>
```

Replace `<version>` with the release version.
