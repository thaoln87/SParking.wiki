## Problem
* Making request to server every 20s, and update UI when operation complete successfully.
* We can not making internet request on the main thread
* Update UI on thread which is not the main thread is not allowed
## Use Handler
_We need two handler, one for background thread, and one for main thread_

![Overview Diagram](https://github.com/thaoln87/SParking/blob/handler_demo/handler.png)

#### Create a thread to making request to the server, this thread has a handler associated with it
```java
public class PhotoDownloadHandlerThread extends HandlerThread {
    private Handler mHandler;

    @Override
    protected void onLooperPrepared() {
        mHandler = new Handler(getLooper());
        mHandler.postDelayed(new PhotoDownloadRunnable(), 20000);
    }
}
```
* [HandlerThread](https://developer.android.com/reference/android/os/HandlerThread.html) is a convenient implement of `HaMeR` which already has a `Looper`, we only need to create a `Handler` for it.
* We use `postDelayed` to post a `Runnable` object to `HandlerThread`'s `MessageQueue`, and this `Runnable` task will be executed by Android system after that
#### Create a Runnable task for this handler
```java
public class PhotoDownloadRunnable implements Runnable {
    private Handler mUIThreadHandler;
    private Handler mTaskHandler;
    /**
     * Making internet request here
     */
    @Override
    public void run() {
        // After request success, we send a message to the main thread's MessageQueue notify that we want to update UI
        Message message = Message.obtain();
        message.obj = payload;  // Payload is our result of request
        mHandler.sendMessage(message);

        // Schedule for 20s next
        mTaskHandler.postDelayed(this, 20000);
    }
}
```
After request is done, we need to schedule for another request by making a call to `postDelayed`
#### We also have to create another handler on the main thread which is responsible for update UI
```java
public class PhotoManager {
    private Handler mHandler;

    /**
     * Call this constructor in main thread to associate handler with the UI thread
     */
    public PhotoManager() {
        mHandler = new Handler(Looper.getMainLooper()) {
            @Override
            public void handleMessage(Message msg) {
                // Update UI
            }
        };
    }
}
```
`Message` object will contain data for our UI
#### And create a PhotoManager instance in MainActivity, this also create a handler associated with the main thread:
```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        PhotoManager photoManager = new PhotoManager();
    }
}
```
Finally, create `HandlerThread` and start it on the main thread
```
HandlerThread thread = new PhotoDownloadHandlerThread();
thread.start();
```
And stop this thread when our activity stop:
```java
@Override
protected void onStop() {
    super.onStop();
    thread.quit();
}
```
## References:
[Communicating with the UI Thread - Official Android Training](https://developer.android.com/training/multiple-threads/communicate-ui.html)

[Android Handler Tutorial - slidenerd](https://www.youtube.com/watch?v=LJ_pUlWzGsc)

[Android App Development for Beginners - 40 - Thread Handlers - thenewboston](https://www.youtube.com/watch?v=SCwU-gy3HoM)