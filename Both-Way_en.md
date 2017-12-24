Sometimes, we need http-like request to transmit data or check the status, like time-out things. Fortunately, WearTools provides this function in `WTBothway`.

You need to know that the Request in `WTBothway` is actually sending Message, and you can use Message or DataMap to respond the Response.

# Sending request

You can make request through `WTBothway.request()`, and pass relative callback in. One callback can only listen to matched class. 

Here’s a demo to show how to get response from Message.

```java
String path = "/bothway/msg/test";
String content = "request test";
WTBothway.request(context, path, content, new WTBothway.BothwayCallback() {
	@Override
	public void onRespond(byte[] data) {
		Log.i(TAG, "Receive reply: " + new String(data));
	}

	@Override
	public void onFailed(int resultCode) {
		Log.e(TAG, "Bothway msg failed: " + resultCode);
		// You can judge whether sending is failed or timeout through resultCode
	}
});
```

# Response request

Normal `WTMessageListener` or Servie can listen to Bothway request. You can judge whether it’s a Bothway request or the normal data by `bothwayId`. If it’s a Bothway request, you will need to response with Message or DataMap as soon as possible. If you take too much time to response, the other side will consider this request as timeout, and deprecated your response directly. 

Here’s a demo to response request as Message.

```java
@Override
protected void onMessageReceived(String nodeId, String path, byte[] data, byte[] bothwayId) {
	super.onMessageReceived(nodeId, path, data, bothwayId);
	if (bothwayId != null) { // Judge whether it’s a Bothway request
		Log.i(TAG, "Receive bothway request msg: " + new String(data));
		// Send response
		WTBothway.response(context, nodeId, path, bothwayId, "reply for " + new String(data), null);
	}
}
```

**Notice:**`bothwayId` have to be passed to response function without any change, or the sender will not receive any callback. Though `path` can be different, you have to pass it without any change for future compatibility. 

You can also response the request with DataMap, by calling `WTBothway.responseDataItem()`.

**Notice:** You have to set `putDataMapRequest.setUrgent();` for your response DataMap, or it will lead to timeout. 