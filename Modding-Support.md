# General

Custom Keycards uses `EVG_KeycardDoor` class for doors logic -> `class EVG_KeycardDoor extends BuildingSuper`. So technically its a building with 1 door, so it uses all vanilla `OpenDoor()` `CloseDoor()` `UnlockDoor()` `LockDoor()` functions.

Here is `EVG_KeycardDoor` class main functions:
```cpp
// This function called every time you swipe right keycard
void OnKeycardDoorOpen(int index) {}

// This function is called every time Keycard Door is automatically closed
void OnKeycardDoorClose(int index) {}

// With this function you can check, if current Keycard Door can be opened with 'className' ItemBase
bool IsRightKeycard(string className) {}
 
// This function will open Keycard Door for 'doorAutoCloseTime' seconds -> will call 'OnKeycardDoorClose()'
// This function was made specially for other mod support. Its never used anywhere in Custom Keycards mod.
// You can add this function to your AI Bot logic, so bots will open door for 'autoCloseTime'
void OpenKeycardDoor(int index, float doorAutoCloseTime = 0) {}

// Returns 'true' if building is Keycard Door
bool IsKeycardDoor() {}

// Plays Error Sound. Used when you swiped wrong keycard
void WrongKeycardError() {}

// Sets AutoClosing Time
void SetAutoCloseTime(float time) {}
// Sets Items to Open (classNames)
void SetItemsToOpen(array<string> list) {}
// Sets Damage To Keycard per use
void SetDamageToKeycard(float damage) {}
// Sets Swipe sound bool
void SetEnableSwipeSound(bool soundBool) {}
// Sets Error sound bool
void SetEnableErrorSound(bool soundBool) {}
// Sets Close sound bool
void SetEnableCloseSound(bool soundBool) {}
// Sets Location string for Notifications
void SetLocation(string name) {}
// Sets Notification time
void SetNotifyTime(int seconds) {}

// Returns Auto Close time
float GetAutoCloseTime() {}
// Returns Damage To Keycard per use
float GetDamageToKeycard() {}

// Returns Sound Bools
bool GetEnableSwipeSound() {}
bool GetEnableErrorSound() {}
bool GetEnableCloseSound() {}

// Returns Location string for Notifications
string GetLocation() {}
// Returns Notifications time
float GetNotifyTime() {}

// Send Notification to ALL players with text, title, image and time. Can be called only from EVG_KeycardDoor class
protected void Keycards_PlayNotificationAlert(string text = "", string title = "", string pathToEdds = "", int seconds = 10) {}
```

Also Custom Keycards has Gates -> `EVG_KeycardGate`. Keycard Gates use different open/close sounds, that can be configured even in default `EVG_KeycardDoor`
```cpp
class EVG_KeycardGate extends EVG_KeycardDoor
{
	void EVG_KeycardGate()
	{
		OpenSound = "KeycardGate_Open";
		CloseSound = "KeycardGate_Close";
	}
}
```