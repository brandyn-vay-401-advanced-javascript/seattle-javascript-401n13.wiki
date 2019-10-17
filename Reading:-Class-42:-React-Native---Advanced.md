Reading Class 42: React Native - Advanced
#### React Native - Advanced
* **React Native Deployments**
	* The native code manages, the native stuff. It’s written in Objective-C (iOS) or Java (Android)
	*  What React Native does is take your JavaScript and use that logic to interact with the native code.
* **How to update your App in the App Store**
	* There are two ways
	1. **Over-the-Air (OTA)**
		* You send an update out, the user downloads it, and the app updates, much like the web. 
			* Typically this happens behind the scenes.
		*  OTA updates are a strong point of React Native. Since the developers, usually write logic in JavaScript (which doesn’t have to be compiled and installed) we can just send out a new JavaScript bundle, and once the user downloads it they have the updated logic! No waiting required.
	2. **App Store**
		* Using the App store means you use the regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk.
		* When you’re doing this, you’re re-compiling the native code and re-bundling the JavaScript. You’re shipping 100% new code and you can do anything at this point. It also means you have to go through the usual review process & waiting period.
* **When to Update**
	* How do you know which update method you can use?
	* **Over-the-Air (OTA)**
		* Let’s say you’ve got all of your app logic in a src directory and your latest round of updates has only made changes inside of that directory. That means you most likely can ship that update out over the air!
		* If you’re only modifying your JavaScript or image assets, it means that information can be bundled up and shipped out over the air because all of the underlying APIs are the same as they were before, your interaction with them is the only thing that has changed.
		* **A word of caution**. Use this extreme flexibility with caution — you really shouldn’t be making significant changes to your app like this. You don’t want to be changing the functionality of your app by changing how things work or by adding features. Doing so can get you in trouble with Apple/Google.
		* If it’s a patch version (bug fix, minor improvement) it can go out OTA. If it’s a major or minor version change, I’m going to send it via the regular app store approval process.
	* **App Store**
		* You would want to go through the app store and that’s whenever you make a decently significant change in your app.
		* The other time you’ll want to go through the app store is when you make any changes to the native app (that being the ios and android directories in your project).
		* Just about any time you upgrade React Native you’re modifying the native project; or whenever you add a third party package and have to run react-native link. That’s a change to your native project and will require you to go through the app store to ensure everything works correctly.
		* When in doubt, go through the app store.
* **Tools**
  * **OTA Updates = CodePush**
  	* CodePush is a tool developed by Microsoft to quickly and easily manage and update your production React Native JavaScript bundles. It’s easy to setup, easy to use, and it’s free.
  * **Native Updates = Fastlane**
  	* Fastlane helps automate many of the repetitive tasks that come along with building the native app. You can think of it as a tool belt and in that tool belt are a variety of tools that handle different pieces of the native development puzzle.
  * **Continuous Integration = Bitrise/CircleCI**
  	* Once you’re ready to invest in total automation (beyond Fastlane) Bitrise and CircleCI are both great options. They allow you to automate the build & deployment process of your native app. No more waiting for the app to build on your machine, and you take the human error element out!

---

#### Checklist to Deploy React Native to Production
* **IOS**
	- [ ] Create a development account with apple (this can take some time for verification so do it early — $99/year)
	- [ ] Add app icons to your app (I typically use this tool to generate all necessary sizes)
	- [ ] Add splash screens to your app (I typically use this tool to generate all necessary sizes)
	- [ ] Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
	- [ ] Select your explicit app id as the bundle identifier in Xcode
	*- [ ]Create development and production certificates for your app (Fastlane match can help with this)
	- [ ] Create development and production provisioning profiles for your app (Fastlane match can help with this)
	- [ ] Create app in iTunes Connect
	- [ ] Upload
	- [ ] …
	- [ ] Profit? 🤑
* **Android**
	- [ ] Create Google Play Developer Account ($25)
	- [ ] Add app icons to your app (I typically use this tool to generate all necessary sizes)
	- [ ] Add splash screens to your app (I typically use this tool to generate all necessary sizes)
	- [ ] Update the package name of your application
	- [ ] Generate the Signed Production APK
	- [ ] Create app in the Google Play Console
	- [ ] Upload
	- [ ] …
	- [ ] Profit? 🤑
* **Other Considerations**
	* Throughly test your app! Uploading a new version of your app isn’t quite as fast as it is on the web so you really want to make sure your app isn’t going to crash 😅
	* Add basic offline support. A network connection isn’t guaranteed (especially if you’re targeting emerging markets) so test things on a disconnected device or at least one with a slow connection
	* Spend time on your release management. I don’t automate much but I do try to make it as easy and error free as possible. Tools like Fastlane and CodePush help a ton.