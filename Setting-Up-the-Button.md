## Setting Up the Button

### Minimum Setup

To use the **Input Remapping Button**, you must:

1. **Add the button to a widget**
2. **Set the Brush Helper Controller Data**
3. **Set the Binding Name**
4. **Set the Input Mapping Context**
5. **Set the Gamepad Accept Key**

---

### Adding the Button to a Widget

1. In the **Widget Editor**, go to the **Palette** window and search for `Input Rebinding`
2. Select the **Input Rebinding Button**
3. Drag the button into the widget's **Hierarchy**

![Screenshot 2025-04-24 085023](https://github.com/user-attachments/assets/164e8c31-de57-40cf-b91a-d1f7a4253b45)

---

### Configuring the Button

1. Select the button in the **Viewport** or in the **Widget Hierarchy**
2. In the button’s **Details Panel**:
   - Set the **Brush Helper Controller Data** to the [`ControllerDataBrushHelper`](https://github.com/badadum/CommonInputRebinding/wiki/Setting-up-Common-UI#steps-to-create-a-controllerdatabrushhelper-asset) asset for the appropriate input device 
   - Set the Binding Name to the [appropriate Input](https://github.com/badadum/CommonInputRebinding/wiki/Setting-up-Enhanced-Input#setup-remapping-in-the-input-mapping-context)
   - Set the [Input Mapping Context](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine#inputmappingcontexts)
   - *(Optional)* Select a **Preview Key**
   - If this is a **gamepad input**, check the `Is Gamepad Key` checkbox
   - Set the **Gamepad Accept Key** to the key defined in your [**Input Action Data Tables**](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-quickstart-guide-for-unreal-engine#2creatinganinputactiondatatable)

For more information, refer to the official documentation:  
**[Common UI Quickstart – Epic Developer Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-plugin-quickstart)**

![Screenshot 2025-04-24 085038](https://github.com/user-attachments/assets/a8a85a91-e804-40dd-b2e2-a8a5e7981591)


---

### Styling the Button


The sample button uses three style sheets.  

![Screenshot 2025-04-24 091944](https://github.com/user-attachments/assets/a197d1d2-6a8d-4423-814b-3f9ba6732639)

You can **duplicate and modify** these, or create new ones to match your project’s UI.

For additional guidance on style sheets, see:  
**[Common UI Widget Library and Widget Styling – Epic Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-ui-plugin-for-advanced-user-interfaces-in-unreal-engine)**



[**Next Setup the Button**](https://github.com/badadum/CommonInputRebinding/wiki/Setting-Up-the-Button)
