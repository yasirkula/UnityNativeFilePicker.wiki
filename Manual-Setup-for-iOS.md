- set the values of **Auto Setup Frameworks** and **Auto Setup iCloud** to *false* at *Project Settings/yasirkula/Native File Picker*
- after building the Unity project, open the Xcode project
- add **MobileCoreServices.framework** to **Link Binary With Libraries** list in **Build Phases** (on Unity 2019.3 or newer, you must add the framework to **UnityFramework** in **TARGETS** list)
- enable **iCloud** in **Capabilities** and make sure that at least one of its *Services* is active

![iCloudCapability](https://github.com/yasirkula/UnityiOSFilePicker/blob/master/.github/screenshots/1.png)

- if your app uses custom file extensions that are unique to your app (e.g. *.mydata*), add them to the **Exported UTIs** or **Imported UTIs** lists in **Info** ([about custom UTIs](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/understanding_utis/understand_utis_declare/understand_utis_declare.html)) (this step is not needed for extensions available in [this list](https://developer.apple.com/library/archive/documentation/Miscellaneous/Reference/UTIRef/Articles/System-DeclaredUniformTypeIdentifiers.html))

![CustomUTIs](https://github.com/yasirkula/UnityiOSFilePicker/blob/master/.github/screenshots/2.png)