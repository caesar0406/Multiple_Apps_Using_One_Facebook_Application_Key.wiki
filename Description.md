For Facebook login implementation in our iOS app, we need to do some setting in our iOS project.

First, install the Facebook SDK with cocoapods or other way.<br />
**pod 'FacebookCore'**<br />
**pod 'FacebookLogin'**<br />
**pod 'FacebookShare'**<br />

We can build the project first to test if "pod install" (or your special method) is OK for your project.
If there is anything wrong after project building, maybe you can try this: <br />

replace "**pod 'FacebookShare'**" with "**pod 'FacebookShare', :git => 'https://github.com/1amageek/facebook-sdk-swift**"<br />

This should be Facebook issue and I don't know when will they will fix it.<br />

----------------------------------------------install SDK finish-------------------------------------------------<br />
<br />
Now, Facebook SDK is ready in your project.<br />
Follow [Facebook Server Site](https://developers.facebook.com/docs/facebook-login/ios/) to setting your Facebook server setting.<br />
<br />
Then, open your info.plist file with source code and add following code in it.<br /><br />
\<key\>CFBundleURLTypes\</key\><br />
\<array\><br />
　\<dict\><br />
　　\<key\>CFBundleURLSchemes\</key\><br />
　　\<array\><br />
　　　\<string\>fb + "**Your Facebook App ID**"\</string\><br />
　　\</array\><br />
　\</dict\><br />
\</array\><br />
\<key\>FacebookAppID\</key\><br />
\<string\>"**Your Facebook App ID**"\</string\><br />
\<key\>FacebookDisplayName\</key\><br />
\<string\>"**Your Login string**"\</string\><br />
<br /><br />
Replace the bold string with your own setting.<br />
This is the scheme code for Facebook to call your App back after the Facebook auth 2.0 procedure.<br /><br />




