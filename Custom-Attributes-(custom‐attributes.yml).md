# Overview
The Custom Attributes system allows server owners and other plugin developers to add custom data to created tools without needing to use the API. Attributes are stored in the item's PersistentDataContainer as a double for easy retrieval, and their final value is calculated like the other attributes (Dig Speed, Attack Damage, Attack Speed, etc).

# Custom Attributes vs Custom Data
You may notice there is also a custom-data option for your materials. The custom-data field represents a value inserted into the part item's Persistent Data Container that is passed directly onto the tool with zero editing or math. This is useful if you need to tag a part or tool as having a certain material or property without using the Modifiers system.

