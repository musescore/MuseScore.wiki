## Summary

- [Screen reader support]
    - [Popular screen readers]
    - [Screen reader modifier key]
    - [JAWS and NVDA]
    - [Development]
    - [Controlling speech output]
    - [Accessibility Tree]
- [Colors and Contrast]
    - [High Contrast themes]

MuseScore 4 has a completely new UI, and it also has completely new accessibility systems for blind and low vision users, as well as users who experience reduced color perception (color blindness).

## Screen reader support
[Screen reader support]: #Screen-reader-support

Users who are blind rely on screen reader programs to describe what is happening on the screen. See [Screen Reader Accessibility in MuseScore 3 (video)] for a demonstration of this process in action. If you want to try it yourself, there's a good chance that you have a built-in screen reader installed already, so you just need to press the relevant shortcut key to turn it on.

[Screen Reader Accessibility in MuseScore 3 (video)]: https://www.youtube.com/watch?v=6bRfouJa6oA&t=67

### Popular screen readers
[Popular screen readers]: #Popular-screen-readers

MuseScore 4's new accessibility system provides a *good* level of support for all of these screen readers. MuseScore 3 only supported NVDA, but support was *excellent*, so it's worth trying MuseScore 3 with NVDA to get an idea for the features that are still missing in MuseScore 4.

Screen Reader<br>*(platform)* | Availability<br>*(licensing)* | On/off shortcut | Modifier key | Settings shortcut
:---:|:---:|:---:|:---:|:---:
__Orca__<br>*(Linux GNOME)* | Built-in<br>*([open source][Orca source repository])* | <kbd>Super</kbd>+<kbd>Alt</kbd>+<kbd>S</kbd> | <kbd>Orca</kbd> = <kbd>Insert</kbd> / <kbd>Caps Lock</kbd> | <kbd>Orca</kbd>+<kbd>Space</kbd><br>or run `orca --setup`
__VoiceOver__<br>*(macOS)* | Built-in<br>*(proprietary)* | <kbd>Cmd</kbd>+<kbd>F5</kbd> | <kbd>VO</kbd> = <kbd>Ctrl</kbd>+<kbd>Alt/Option</kbd><br>/ <kbd>Caps Lock</kbd> | <kbd>VO</kbd>+<kbd>F8</kbd>
__Narrator__<br>*(Windows)* | Built-in<br>*(proprietary)* | <kbd>Windows</kbd>+<kbd>Ctrl</kbd>+<kbd>Enter/Return</kbd> | <kbd>Narrator</kbd> = <kbd>Caps Lock</kbd> | <kbd>Windows</kbd>+<kbd>Ctrl</kbd>+<kbd>N</kbd>
__NVDA__<br>*(Windows)* | [Free][NVDA download]<br>*([open source][NVDA source repository])* | Off only: <kbd>NVDA</kbd>+<kbd>Q</kbd><br>Toggle speech: <kbd>NVDA</kbd>+<kbd>S</kbd> | <kbd>NVDA</kbd> = <kbd>Insert</kbd> / <kbd>Caps Lock</kbd> | <kbd>NVDA</kbd>+<kbd>N</kbd>
__JAWS__<br>*(Windows)* | [Paid][JAWS download]<br>*(proprietary)* | Off only: <kbd>JAWS</kbd>+<kbd>F4</kbd> | <kbd>JAWS</kbd> = <kbd>Insert</kbd> / <kbd>Caps Lock</kbd> | <kbd>JAWS</kbd>+<kbd>J</kbd>

[Orca source repository]: https://gitlab.gnome.org/GNOME/orca
[NVDA download]: https://www.nvaccess.org/download/
[NVDA source repository]: https://github.com/nvaccess/nvda
[JAWS download]: https://support.freedomscientific.com/Downloads/JAWS

- On laptops and small keyboards, the <kbd>fn</kbd> modifier may be required to simulate missing keys:
    - <kbd>Insert</kbd> is usually <kbd>fn</kbd>+<kbd>Delete</kbd> or <kbd>fn</kbd>+<kbd>Return</kbd>.
    - <kbd>Page Up</kbd>, <kbd>Page Down</kbd>, <kbd>Home</kbd> and <kbd>End</kbd> are usually <kbd>fn</kbd> and <kbd>Up</kbd>, <kbd>Down</kbd>, <kbd>Left</kbd> or <kbd>Right</kbd> respectively.
- On Linux, <kbd>Super</kbd> means either the <kbd>Windows</kbd> or <kbd>Cmd</kbd> key depending on whether you have a Windows- or Mac-style keyboard.
- If NVDA's desktop shortcut is installed then you can launch it with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>, otherwise you can set this up [manually][JAWS and NVDA].

### Screen reader modifier key
[Screen reader modifier key]: #Screen-reader-modifier-key

All screen readers have a special "override" or "escape" modifier key named after themself (VoiceOver's key is abbreviated to just "VO"). This modifier simply refers to an actual key on your keyboard (often <kbd>Insert</kbd> or <kbd>Caps Lock</kbd>) that must be pressed in order to send subsequent keystrokes to the screen reader instead of to the focussed application. So when you see <kbd>NVDA</kbd>+<kbd>N</kbd> in the table above, that actually means to press <kbd>Insert</kbd>+<kbd>N</kbd> unless you have chosen to use a different key as modifier in NVDA's settings.

All screen readers provide an option to use <kbd>Caps Lock</kbd> as the modifier key (Orca and JAWS refer to this setting as "Laptop mode" or "Keyboard layout: Laptop" respectively). If you do lots of testing with different screen readers then you might want to consider using <kbd>Caps Lock</kbd> as the modifier for all of them.

If you need <kbd>Caps Lock</kbd>'s regular functionality (i.e. to type capital letters), press it twice in quick succession, or use <kbd>Shift</kbd> and a letter key instead. Alternatively, simply turn off the screen reader because the modifier is only active while the screen reader is running.

### JAWS and NVDA
[JAWS and NVDA]: #JAWS-and-NVDA

Despite Windows having a built-in screen reader (Narrator), the [vast majority](https://webaim.org/projects/screenreadersurvey10/#primary) of blind users still rely on JAWS or NVDA, so it's important that we continue to test with all of these screen readers.

JAWS is a paid product but it has a free demo mode. When you launch JAWS without a license, it will prompt you to restart your computer to use the 40 minute demo mode. However, if you simply ignore the dialog (don't close it) then you can continue using JAWS for a minute or two without restarting, which is enough time to test a feature in MuseScore. JAWS will quit after the minute is up, but you can relaunch it again immediately and use it for another minute (e.g. to test another feature).

If you opted to install NVDA's desktop shortcut then you can launch it with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>. If not, you can set this up manually using the process below. The same process can be used to create a keyboard shortcut for JAWS.

1. Create a __shortcut file__ that points to the NVDA or JAWS executable.
    1. Locate the executable in `C:\Program Files`.
    2. Right-click on the executable and choose **Copy**.
    3. Go to your desired location for the shortcut, such as:
        - Desktop
        - Start Menu, just for you: `%APPDATA%\Microsoft\Windows\Start Menu\Programs`
        - Start Menu, for all users: `%ProgramData%\Microsoft\Windows\Start Menu\Programs`
    4. Right-click and choose __Paste shortcut__.
2. Assign a __shortcut key__ to your new __shortcut file__.
    1. Right click on the shortcut file and choose __Properties__.
    2. Under the __Shortcut__ tab, use the option to assign a __shortcut key__, such as:
        - NVDA: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>
        - JAWS: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>J</kbd>.

### Development
[Development]: #Development

See [FOSDEM 2020: Accessibility in MuseScore (video)] for an overview of accessibility concepts and development practice.

Basically, MuseScore needs to provide screen readers with accurate information about all objects in the UI, including:

[FOSDEM 2020: Accessibility in MuseScore (video)]: https://www.youtube.com/watch?v=wPe10NXbTfE

- UI controls (buttons, checkboxes, radio buttons, combo boxes, etc).
- Items within views (list items, tree view items, table cells).
    - In particular, items (elements) in the score view (notes, rests, text, symbols, etc).

### Controlling speech output
[Controlling speech output]: #Controlling-speech-output

MuseScore doesn't tell the screen reader exactly what to say. Instead, it lets the screen reader know:

- What objects are available and how they are related (i.e. the [Accessibility Tree]).
- The __name__ of each object, and the object's __description__ if there is one.
- What __role__ each object has (button, text, checkbox, list item, etc.).
- What __state__ each object is in (selected or deselected, enabled or disabled, etc.).

Most important of all, MuseScore tells the screen reader which object currently has **keyboard focus**.

It's up to the screen reader to decide how much of this information it wants to share with the user. The name and role are nearly always spoken (e.g. *"Load button"* or *"Button: Load"*). Other information might be shared only if certain conditions are met, like if it has changed since the object last had keyboard focus. The exact output depends on the screen reader and its verbosity settings, which can be adjusted by the user.

On the rare occasion that we do need to tell the screen reader exactly what to say, such as a status message like "Download complete.", this usually involves creating a dummy accessible object with the following properties:

- __Name:__ "Download complete." (i.e. the status message itself).
- __Description:__ "" (i.e. an empty string).
- __Role:__ `Text`, `Item`, `Label` or any silent role.
- __State:__ `None`, `Default`, or any silent state.

The aim is to get the screen reader to say the name and nothing else, which may require a bit of trial and error with different roles and states until you find values that are not spoken (it may require [different roles or states on each platform](https://github.com/shoogle/accessibility-qt-chart-example/blob/872e2d03afcb824cd7ba3003bb81ebebaec47e72/accessiblepieview.cpp#L171-L184)). In MuseScore 3 it was necessary to make the dummy object an actual UI object, like a invisible button or text label just there for accessibility purposes, but in MuseScore 4 it should be possible to create accessible objects that do not correspond to real objects in the UI.

### Accessibility Tree
[Accessibility Tree]: #Accessibility-Tree

Accessible UI objects exist in a strict hierarchy where every object has exactly **one parent object** (except the root object, which has no parent) and **zero or more child objects**. The root object is usually MuseScore's main application window or another dialog.

> **Main window _(root object)_**
> - **Toolbars _(section)_**
>     - Main toolbar _(panel)_
>         - Home button _(control)_
>         - Score button _(control)_
>         - Publish button _(control)_
>     - Notation toolbar _(panel)_
>         - Parts button _(control)_
>         - Mixer button _(control)_
>     - ...
> - **Palettes _(section)_**
>     - ...
> - **Notation view _(section)_**
>     - Score tab bar _(panel)_
>         - ...
>     - Score _(panel)_
>         - Note _(engraving item)_
>         - Rest _(engraving item)_
>         - ...
>  - **...**

The accessibility tree must be consistent for accessibility to work. This means, if Object A identifies Object B as one of its children, then Object B must identify Object A as its sole parent.

These free tools enable you to explore the accessibility tree to check that parent-child relationships are consistent and refer to the objects you expect.

- Accerciser for Linux
- [Accessibility Insights for Windows](https://accessibilityinsights.io/downloads/)

## Colors and Contrast
[Colors and Contrast]: #Colors-and-Contrast

TODO.

### High Contrast themes
[High Contrast themes]: #High-Contrast-themes

TODO.