## Setting up Enhanced Input

### Minimum Setup

To use **Enhanced Input** with this plugin, follow these steps:

1. **Enable the Enhanced Input Plugin**
2. **Enable User Settings for Enhanced Input**
3. **Set a default User Settings Class for Enhanced Input**
4. **Set a default Player Mappable Key Profile Class**
5. **Create and use Enhanced Input Mapping Contexts and Input Actions**

---

### Enabling the Enhanced Input Plugin

From the editor toolbar, go to `Edit -> Plugins`, then search for **Enhanced Input Plugin**.  
Enable the plugin and restart the editor.


![Screenshot 2025-04-24 084846](https://github.com/user-attachments/assets/bb247e4d-2807-4e31-9aa4-696464ae1ef4)

---

### Enable User Settings

1. Open `Edit > Project Settings > Engine > Enhanced Input`
2. Under **User Settings**, check **Enable User Settings (Experimental)** to enable it
3. Verify that the **User Setting Class** and **Default Player Mappable Key Profile Class** are set to the appropriate values


![Screenshot 2025-04-24 084905](https://github.com/user-attachments/assets/c2e4821a-0197-4323-95e1-3fdcc8ea9aa8)

### Setup Remapping in the Input Mapping Context

Under each action in the Input Mapping Context asset, set the **Player Mappable Key Settings** with a Name and Display Name. The Name you set here must be unique and will be used by the button for the **Binding Name**.

![Screenshot 2025-04-24 101202](https://github.com/user-attachments/assets/b8a98dd2-324f-49f0-bbfe-7a08b5bdbbdc)

More detailed information on setting up Enhanced Input can be found in the [**Epic Documentation**](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine#inputmappingcontexts)


[**Next Setup the Button**](https://github.com/badadum/CommonInputRebinding/wiki/Setting-Up-the-Button)