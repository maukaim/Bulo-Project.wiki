# EventChannel for Platform Custom Logic 

The EventChannels are very useful when it comes to communicate with native features. In this wikipage I will show you the current practice to use them in Bulo, with Platform specific examples.  

### Consume EventChannels on the Dart side  

In Dart the consumption is done  first by creating an EventChannel object with the uniq channel id:
```dart
const myEventChannel = EventChannel('com.maukaim.bulo/full_screen_state');
```  

The best practice is to prefix the id with a uniq project identifier, for Bulo it's `com.maukaim.bulo` .  


We then need to listen to the result and react. The very simple way is using `listen` method:
```dart
eventChannel.receiveBroadcastStream().listen(_onEvent, onError: _onError);

// Later in code.....

void _onEvent(Object event) {
// Handle the object
}

void _onError(Object error) {
// Handle the error
}
```  

In Bulo project, the current approach used is to map the stream result to a specific type and encapsulate it in a `StreamProvider` from **Riverpod**. We then use this provider to consume the new information asynchronously popping.  
```dart 
// I know this is supposed to be Booleans I get

final fullscreenStatusProvider = StreamProvider<bool>((ref) {
  return myEventChannel.receiveBroadcastStream().map((event) => event as bool);
});  

// Somewhere in a ConsumerWidget's build method
// ...
Widget build(BuildContext context, WidgetRef ref) {
  final fullScreenStateStream = ref.watch(fullscreenStatusProvider);
  // Logic using this AsyncValue...

}
```  

### Produce on the EventChannels in the platform specific codebase. 

#### MacOS - Swift. 

In MacOS platform, you use `FlutterStreamHandler` class to handle the EventChannel. You may either make the class **inherit** from it or you can do an `extension` of your class. With inheritance on AppDelegate :  

```swift
@NSApplicationMain
class AppDelegate: FlutterStreamHandler {
    var eventSink: FlutterEventSink?

    func methodThatIsAtTheRightTimeForLifeCycle(){
        let controller: FlutterViewController = self.mainFlutterWindow?.contentViewController as! FlutterViewController
        let fullscreenChannel = FlutterEventChannel(name: "com.maukaim.bulo/full_screen_state", binaryMessenger: controller.engine.binaryMessenger)
        
        fullscreenChannel.setStreamHandler(self)

    }

    func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
        eventSink = events
        // why not a first event here? like eventSink?
        return nil
    }
    
    func onCancel(withArguments arguments: Any?) -> FlutterError? {
        eventSink = nil
        return nil
    }

   func somewhereUsingItToNotifyDart(){
       //sending bool true to dart
       eventSink?(true)
   }
}
```  

#### Windows - cpp?? 
//TODO-ANTOINE 


