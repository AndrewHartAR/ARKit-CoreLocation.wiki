In this section, learn (in tutorial style) how to create a new ARKit-CoreLocation project from scratch.  This will walk you through the process of creating the 360iDev AR Navigation App.

1. Create a new Project

![1-new-project](https://user-images.githubusercontent.com/2284832/64928468-e3b7f300-d7d5-11e9-8e06-dbee551aa184.png)

2. `NSCameraUsageDescription`: ARKit requires use of the Camera, so we need to update the `Info.plist` file to add a description for the app:

![2-camera-usage](https://user-images.githubusercontent.com/2284832/64928467-e3b7f300-d7d5-11e9-86ce-418872ad55e3.png)

3. `NSLocationWhenInUseUsageDescription`: ARCL requires use of Location Services, so we need to update `Info.plist` with a description for the key to tell users why we're using location services.

![3-location-usage](https://user-images.githubusercontent.com/2284832/64928466-e3b7f300-d7d5-11e9-8d2a-1542a5aa5297.png)

4. Tooling: Setup the Gemfile (cocoapods + fastlane) with your favorite editor.

![4-tooling](https://user-images.githubusercontent.com/2284832/64928465-e3b7f300-d7d5-11e9-82a7-b40bd5404b35.png)

5. Tooling: Install bundler and then use bundler to install the gems for us.

![5-tooling](https://user-images.githubusercontent.com/2284832/64928464-e3b7f300-d7d5-11e9-8c68-368c1b8ed344.png)

6. Tooling: `pod init` will create a new Podfile for us, we'll edit it after this step.

![6-tooling](https://user-images.githubusercontent.com/2284832/64928463-e3b7f300-d7d5-11e9-90fc-9ed9a2164fff.png)

7. Podfile: We edit the Podfile that was generated

![7-tooling](https://user-images.githubusercontent.com/2284832/64928462-e3b7f300-d7d5-11e9-9f18-d94f054dfc17.png)
- Platform minimum = iOS 11
- We add the ARCL pod (you can use git protocol or https protocol)

8. Tooling: `pod install`

![8-pod-install](https://user-images.githubusercontent.com/2284832/64928461-e3b7f300-d7d5-11e9-8bc2-b41874cf598f.png)

- Close your Xcode project
- Open the `xcworskapce` file now.

`NOTE: At this point, you may deviate from this tutorial if you're ready to start building your own ARCL project and don't wish to build the example project that this tutorial is demonstrating.`

[Next: Creating a new ARCL App: Part 2](https://github.com/ProjectDent/ARKit-CoreLocation/wiki/Creating-a-new-ARCL-App:-Part-2)