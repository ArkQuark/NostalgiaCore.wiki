# ServerAPI

## Functions
### _static_ **request**
* Args: None
* Returns **PocketMinecraftServer** instance.
```
ServerAPI::request();
```
### **addHandler**
* Args: (event<String>, handler<Array>, priority<int> = 5)
> event - [[name of the event | Events]], priority - optional value
* Returns: None
```
addHandler("player.block.break", array($this, "handleEvent"));
addHandler("player.quit", array($this, "handleEvent"), 1);
```
### 
## Variables
### **console**
* contains instance of [[ConsoleAPI]]
### **level**
* contains instance of [[LevelAPI]]
### **block**
* contains instance of [[BlockAPI]]
### **chat**
* contains instance of [[ChatAPI]]
### **ban**
* contains instance of [[BanAPI]]
### **entity**
* contains instance of [[EntityAPI]]
### **time**
* contains instance of [[TimeAPI]]
### **player**
* contains instance of [[PlayerAPI]]
### **tile**
* contains instance of [[TileAPI]]