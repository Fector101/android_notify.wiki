You Run your **Python** code from a Notification Button without opening the app and
**without `python-osc`**, The Java receiver forwards the tap straight to a Python
listener object in the same process.

Side Note: The older [Communicate with Service](How-to-Use-Buttons-to-Communicate-with-Service)
page does the same job by sending OSC/UDP to the service.

## Point to needed files

Let's say your service name is `Wallpapercarousel`

```ini
# buildozer.spec
android.add_src = src
p4a.hook = p4a/hook.py
services = Wallpapercarousel:./services/wallpaper.py:foreground
requirements = python3, kivy, pyjnius, android-notify>=1.60.6
```

## Add the receiver in p4a.hook

- Change `package` to your `buildozer.spec` -> `"package.domain.package.name"`.
- Add `android:process` (p4a gives every `services =` entry one, e.g. `:service_Wallpapercarousel`). The
  receiver must be delivered in the *same* process as the listener, otherwise the Python
  object you registered isn't visible and the tap is dropped.

```python
# p4a/hook.py
from pathlib import Path
from pythonforandroid.toolchain import ToolchainCL #type: ignore

package = "org.wally.waller"
service_name = "Wallpapercarousel"
java_receiver_name = "CarouselReceiver"
def after_apk_build(toolchain: ToolchainCL):
    manifest_file = Path(toolchain._dist.dist_dir) / "src" / "main" / "AndroidManifest.xml"
    old_manifest = manifest_file.read_text(encoding="utf-8")
    
    receiver_xml = f'''
    <receiver android:name="{package}.{java_receiver_name}"
              android:process=":service_{service_name}"
              android:enabled="true"
              android:exported="false">
        <intent-filter>
            <action android:name="ACTION_SKIP" />
            <action android:name="ACTION_STOP" />
        </intent-filter>
    </receiver>
    '''

    new_manifest = old_manifest.replace('</application>', f'{receiver_xml}\n</application>')
    manifest_file.write_text(new_manifest, encoding="utf-8")
    print("Receiver added" if old_manifest != new_manifest else "Failed to add receiver")
```

## Broadcast Listener (Java)

- Change the first line to your `buildozer.spec` -> `"package.domain.package.name"`.
- `onReceive` runs on the main thread, so blocking work goes on a `new Thread(...)`.

```java
// src/CarouselReceiver.java
package org.wally.waller;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.util.Log;

public class CarouselReceiver extends BroadcastReceiver {

    private static final String TAG = "CarouselReceiver";

    // Python implements this and hands over a proxy via setListener().
    public interface CarouselButtonListener {
        void onSkip();
        void onStop();
    }

    private static CarouselButtonListener listener;

    public static void setListener(CarouselButtonListener l) {
        listener = l;
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        final String action = intent.getAction();
        Log.d(TAG, "Action received: " + action);

        final CarouselButtonListener current = listener;
        if (current == null) {
            Log.w(TAG, "No Python listener registered");
            return;
        }


        switch (action == null ? "" : action) {
            case "ACTION_SKIP": current.onSkip(); break;
            case "ACTION_STOP": current.onStop(); break;
            default: Log.w(TAG, "Unknown action: " + action);
        }

    }
}
```

## Python Listener

- Use `get_package_name()` instead of typing the package — it returns the package the app
  was actually built with, so the same code works for any `package.domain`/`package.name`.
- Keep a **strong reference** to the listener (a module global). A jnius proxy that only
  Java holds can be garbage-collected and the calls silently stop.

```python
# services/wallpaper.py
from jnius import PythonJavaClass, java_method, autoclass
from android_notify import Notification
from android_notify.config import get_package_name

_package = get_package_name()
_listener = None  # strong ref

class CarouselButtonListener(PythonJavaClass):
    __javainterfaces__ = [f'{_package.replace(".", "/")}/CarouselReceiver$CarouselButtonListener']
    __javacontext__ = 'app'

    @java_method('()V')
    def onSkip(self):
        print("Python got: SKIP")

    @java_method('()V')
    def onStop(self):
        print("Python got: STOP")

def register_carousel_button_listener():
    global _listener
    CarouselReceiver = autoclass(f'{_package}.CarouselReceiver')
    _listener = CarouselButtonListener()
    CarouselReceiver.setListener(_listener)


notification = Notification(title="Carousel")
notification.addButton(text="Skip", receiver_name="CarouselReceiver", action="ACTION_SKIP")
notification.addButton(text="Stop", receiver_name="CarouselReceiver", action="ACTION_STOP")
```

`receiver_name` resolves to `<package>.CarouselReceiver`, so the Java class name must match.

Register it **from inside the service**, before you show the notification:

```python
service = get_python_service()
service.startForeground(notification.id, builder.build(), foreground_type)
register_carousel_button_listener()
```

## Help

- Buttons grayed out? You forgot the `p4a.hook` step that edits `AndroidManifest.xml`.
- Nothing in Python? The tap was dropped. Check logcat for `No Python listener registered`
  (listener not set yet, or the receiver is running in a different process than your
  listener — add `android:process`).
- `ClassNotFoundException`? The Java `package` line and `receiver_name`/`get_package_name()`
  must all agree.

## Working Sample App: [wallpaper carousel app](https://github.com/Fector101/wallpaper-carousel)
