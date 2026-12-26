A wrapper for WatchConnectivity on iOS and Wearable APIs on Android

## Features

Communication directions:
- Android phone to Wear OS
- Wear OS to Android phone
- iPhone to Apple Watch

Communication methods:
- Send messages
- Receive messages
- Update context
- Receive context

Other features:
- Check if watches are supported by the current platform
- Tell if a watch is paired
  - On Android it is not possible to check if a watch is paired. This plugin checks if either the Wear OS or Galaxy Wearable apps are installed.
- Tell if the counterpart is reachable
  - On Android it is not possible to tell if the counterpart app is reachable. This plugin checks if any nodes are connected.

## Requirements

On Android, the watch and phone apps must:
- Have the same package name
- Be signed with the same key

## Usage

<!-- embedme readme/usage.dart -->
```dart
import 'package:watch_connectivity/watch_connectivity.dart';

void example() {
  final watch = WatchConnectivity();

  // Get the state of device connectivity
  watch.isPaired;
  watch.isReachable;

  // Get existing data
  watch.applicationContext;
  watch.receivedApplicationContexts;

  // Send data
  watch.sendMessage({'data': 'Hello'});
  watch.updateApplicationContext({'data': 0});

  // Listen for updates
  watch.messageStream.listen(null);
  watch.contextStream.listen(null);
}

```

## Native Android / Wear OS

If one side of your app is native Android/Wear OS (instead of Flutter), payloads are Java-serialized `Map<String, Any>` objects sent over the Wearable Data Layer API:

- Messages use path `"watch_connectivity"` via `MessageClient`
- Application context uses path `"/watch_connectivity"` via `DataClient`

```kotlin
import java.io.ByteArrayInputStream
import java.io.ByteArrayOutputStream
import java.io.ObjectInputStream
import java.io.ObjectOutputStream

fun Map<String, Any>.toBytes(): ByteArray =
    ByteArrayOutputStream().use { baos ->
        ObjectOutputStream(baos).use { oos ->
            oos.writeObject(this)
        }
        baos.toByteArray()
    }

@Suppress("UNCHECKED_CAST")
fun ByteArray.asMap(): Map<String, Any>? =
    try {
        ObjectInputStream(ByteArrayInputStream(this)).use { ois ->
            ois.readObject() as? Map<String, Any>
        }
    } catch (_: Exception) {
        null
    }
```

Example receiving and sending messages on Wear OS:

```kotlin
// Receive messages in a WearableListenerService (or MessageClient.OnMessageReceivedListener)
override fun onMessageReceived(messageEvent: MessageEvent) {
    if (messageEvent.path != "watch_connectivity") return
    val data = messageEvent.data.asMap() ?: return
    // Handle data
}

// Send a message back to Flutter
val payload = hashMapOf<String, Any>("data" to "Hello from Wear OS").toBytes()
Wearable.getNodeClient(context).connectedNodes.addOnSuccessListener { nodes ->
    nodes.forEach { node ->
        Wearable.getMessageClient(context)
            .sendMessage(node.id, "watch_connectivity", payload)
    }
}
```

Application context uses the same `toBytes()` / `asMap()` helpers with `DataClient` on path `"/watch_connectivity"`.
