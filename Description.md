For Facebook login implementation in our iOS app, we need to do some setting in our iOS project.

First, install the Facebook SDK with cocoapods or other way.
pod 'FacebookCore'
pod 'FacebookLogin'
pod 'FacebookShare'

We can build the project first to test if "pod install" (or your special method) is OK for your project.
If there is anything wrong after project building, maybe you can try this: 

replace "**pod 'FacebookShare'**" with "**pod 'FacebookShare', :git => 'https://github.com/1amageek/facebook-sdk-swift**"

This should be Facebook issue and I don't know when will they will fix it.



