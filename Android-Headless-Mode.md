## Android Headless Setup

- With your app open in *Android Studio*, browse the __`app`__ folder to find the __`MainActivity`__ class.  Right-click the *containing folder* and click __*New &gt; Java Class*__.
![](https://dl.dropbox.com/s/ao511vydybru03y/capacitor-background-fetch-headless-setup-step1.png?dl=1)

- You __MUST__ name the file __`BackgroundFetchHeadlessTask`__.
![](https://dl.dropbox.com/s/h15plzjh8mcsbur/capacitor-background-fetch-headless-setup-step2.png?dl=1)

- Add the following Java code to __`BackgroundFetchHeadlessTask`__, taking care to preserve the top line:

__`package com.your.package.name`__:


```java
package com.your.package.name  // <-- DO NOT REPLACE THIS LINE!!!!!!!!!!!!

/// ---------------- Paste everything BELOW THIS LINE: -----------------------
import android.content.Context;
import android.util.Log;

import com.transistorsoft.tsbackgroundfetch.BackgroundFetch;
import com.transistorsoft.tsbackgroundfetch.BGTask;

public class BackgroundFetchHeadlessTask{
    public void onFetch(Context context,  BGTask task) {
        // Get a reference to the BackgroundFetch Android API.
        BackgroundFetch backgroundFetch = BackgroundFetch.getInstance(context);
        // Get the taskId.
        String taskId = task.getTaskId();
        // Log a message to adb logcat.
        Log.d("MyHeadlessTask", "BackgroundFetchHeadlessTask onFetch -- CUSTOM IMPLEMENTATION: " + taskId);

        boolean isTimeout = task.getTimedOut();
        // Is this a timeout?
        if (isTimeout) {
          backgroundFetch.finish(taskId);
          return;
        }
        // Do your work here...
        //
        //
        // Signal finish just like the Javascript API.
        backgroundFetch.finish(taskId);
    }
}
```

## Testing Your Headless-task:

After terminating your app with Javascript configuration above, simulate a fetch-event while observing __`$ adb logcat`__

In the following command, replace __`com.your.app.package.name`__ with your app's *actual* package-name:

```bash
adb shell cmd jobscheduler run -f com.your.app.package.name 999
```

&nbsp;

 ```bash
 $ adb logcat

 TSBackgroundFetch: - Background Fetch event received: capacitor-background-fetch
 MyHeadlessTask: BackgroundFetchHeadlessTask onFetch -- CUSTOM IMPLEMENTATION: capacitor-background-fetch
 TSBackgroundFetch: - finish: capacitor-background-fetch
 TSBackgroundFetch: - jobFinished

 ```