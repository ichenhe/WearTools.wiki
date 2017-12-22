For some unknown reason, all listeners cannot be released in a short time, even if it is removed or set to null. For now, we consider this issue as an internal issue in tic sdk, and we have contacted Ticwear for further assistance, but no progress have been made for now. If you new the listener in the Activity, the Activity will not be recycled in time, and will lead to memory leak. 

There are two solutions.

# Inherit Activity provided by WearTools (recommend)

WearTools provides three Activities, which are `WTActivity` `WTAppCompatActivity` `WTFragmentActivity`. They are inherited from `Activity` `AppCompatActivity` `FragmentActivity`.

This three classes have been implemented inside, to prevent memory leak. You can use `addMessageListener()` and `addDataListener()` provided by Activity to start the listener, and override `onMessageReceived()` `onDataChanged()` `onDataDeleted()` to get return call. By default, it will remove the listener by `onPause()`, and register the listener by `onResume()`. 

Here’s a demo to show how to inherit `WTActivity` and start listening.

```java
public class MainActivity extends WTActivity {
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        addMessageListener(); // Start msg listening
        addDataListener(); // Start data listening
    }

    @Override
    protected void onMessageReceived(String nodeId, String path, byte[] data, byte[] bothwayId) 	{
		super.onMessageReceived(nodeId, path, data, bothwayId);
		Log.i(TAG, "Receive msg: " + new String(data));
    }

    @Override
    protected void onDataChanged(String path, DataMap dataMap) {
        super.onDataChanged(path, dataMap);
        Log.i(TAG, "Receive data: " + s);
    }

    @Override
    protected void onDataDeleted(String path) {
        super.onDataDeleted(path);
        Log.i(TAG, "Del data: " + path);
    }
}
```

# Customize static class inherited listener (not recommend)

Actually, the three activities provided by WearTools are using this solution. Thus, inheriting from them are more convenient. If you want, you can also define static inherited class to implement your listener. 

This solution is defining the listener class as static class, avoiding reference of other class. To change other class’s variable in callback, you can add a weak reference. 

Here’s a demo.

```java
public class MainActivity extends Activity {
	private MyMessageListener messageListener;
	private MyDataListener dataListener;
  
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		messageListener = new MyMessageListener(this);
		dataListener = new MyDataListener(this);
	}
  
	@Override
	protected void onResume() {
        super.onResume();
		WTRegister.addMessageListener(this, messageListener);
		WTRegister.addDataListener(this, dataListener);
    }
  
	@Override
	protected void onPause() {
        if (messageListener != null)
            WTRegister.removeMessageListener(this, messageListener);
        if (dataListener != null)
            WTRegister.removeDataListener(this, dataListener);
        super.onPause();
	}

	// Define static class WTMessageListener
	private static class MyMessageListener extends WTMessageListener {
		private WeakReference<WTActivity> mActivityWeakReference;

		public MyMessageListener(@NonNull WTActivity activity) {
			mActivityWeakReference = new WeakReference<WTActivity>(activity);
		}

		@Override
		public void onMessageReceived(String nodeId, String path, byte[] data, byte[] 		 bothwayId) {
			WTActivity activity = mActivityWeakReference.get();
			if (activity == null) return;
         	// Do something here.
		}
	}

	// Define static class WTDataListener 
	private static class MyDataListener extends WTDataListener {
		private WeakReference<WTActivity> mActivityWeakReference;

		public MyDataListener(@NonNull WTActivity activity) {
			mActivityWeakReference = new WeakReference<>(activity);
		}

		@Override
		public void onDataChanged(String path, DataMap dataMap) {
			WTActivity activity = mActivityWeakReference.get();
			if (activity == null) return;
			// Do something here.
		}

		@Override
		public void onDataDeleted(String path) {
			WTActivity activity = mActivityWeakReference.get();
			if (activity == null) return;
			// Do something here.
		}
	}
}
```