# Shortcuts

A keyboard shortcut is a series of one or several keys that invoke to perform an [action](Actions.md) (see [Interact workflow](Interact-workflow.md))  
The same keyboard shortcut can perform different actions depending on the context in which we are now, for example, one combination of `Ctrl+B` performs the action add a measure if something is selected in the notation or make the text bold if we are editing text.  

## Implementation 
  
The general idea is that we load a list of shortcuts from a file when we press a shortcut key, we look for shortcuts corresponding to this sequence, and depending on the current context, we perform the corresponding action (or do nothing if the current context does not correspond to the assigned action)  
  
We want to keep the keyboard shortcut compatible with MuseScore 3.0. So, decisions on how to implement shortcuts in MuseScore 4.0 are mainly dictated by this requirement.

### Shortcut declaration  
   
The shortcuts are declared in the `shortcuts.xml` file.
(for MacOS a separate file with the `shortcuts-Mac.xml` and for a separate one for the `shortcuts_AZERTY.xml` layout)  
For example:  
```
  <SC>
    <key>text-b</key>
    <seq>Ctrl+b</seq>
    </SC>
  <SC>
    <key>text-word-left</key>
    <seq>Ctrl+Left</seq>
    </SC>
  <SC>
    <key>text-word-right</key>
    <seq>Ctrl+Right</seq>
    </SC>
```

`key` - action name  
`seq` - keyboard shortcut 
   
These files correspond to MuseScore 3.0 unchanged. 
   
### Shortcut activation 

When we press the keyboard shortcuts, the method is called: `void ShortcutsController::activate(const std::string& sequence)`.  
The shortcut controller getting a list of shortcuts from the shortcut registry (loaded from a file) for the given sequence. For each shortcut found, we get an action to be performed. An action has a `ApplicationContext` property when we can send it. We compare the action context and the current application context, if they match, we dispatch the action through the action dispatcher.  

### Actions and ApplicationContext   
  
When declaring an action, as an action property, we indicate possible application contexts (one or more) in which this action is typically sent.     
In fact, the actions and the application context are not directly related, that is, architecturally, in general cases, we can send any action at any time and it should be executed if it can. We add the application context as an action property just for convenience, so that the declaration is in one place.  


### Current ApplicationContext   
   
At each moment of time, the application is in one context. The current application context is determined in `ApplicationContext GlobalContext::currentApplicationContext() const` (`IApplicationContext` interface)


