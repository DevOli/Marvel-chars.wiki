# SwiftLint
A detail to setup SwiftLint over Xcode

1.	First add the line “pod 'SwiftLint' “ into pod File.

2.	On XCode go to project file in the left menu, the first file on directory tree. Then go to Build Phases

 ![SwiftLint1](https://i.ibb.co/hC5nw9Y/swiftlint1.png)

3.	Push the Add button and select New Run Script Phase

 ![SwiftLint2](https://i.ibb.co/QNRzGKF/swiftlint2.png)

4.	Set the name in the Label and insert the script

 ![SwiftLint3](https://i.ibb.co/tMKmk6n/swiftlint3.png)

5.	Leave the script as the last item of list and Build the app.

 ![SwiftLint4](https://i.ibb.co/rd5z7Bd/swiftlint4.png)

6.	SwiftLint give us the detail of warning and error to fix.

 ![SwiftLint5](https://i.ibb.co/Fz6pv50/swiftlint5.png)

7.	On Xcode, select "Preferences -> Locations". Chances are that your Command Line Tools are not set. Select the suggested Xcode-tools location and you are done.

 ![SwiftLint6](https://i.ibb.co/nQ2fk3L/swiftlint6.png)

8.	Finally, include the .swiftlint.yml file on the root of the Xcode project. In the file is necessary define the directories and rules.

 ![SwiftLint7](https://i.ibb.co/QcKDyR6/swiftlint7.png)

