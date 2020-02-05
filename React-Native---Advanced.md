## Read
* [introduction to react native deployments](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)
* [react native deployment checklist](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)
* [react native device specific coding](https://facebook.github.io/react-native/docs/platform-specific-code)

## How to Update
Your app is out there in the app stores. How do you update it? There are two ways.
### Over-the-Air (OTA)
If it’s a patch version (bug fix, minor improvement) it can go out OTA. If it’s a major or minor version change, I’m going to send it via the regular app store approval process.

### App Store
Whenever you make a decently significant change in your app; even though it’s a pain to wait it’s best to play it safe and go through the normal process.
Just about any time you upgrade React Native you’re modifying the native project; or whenever you add a third party package and have to run react-native link. That’s a change to your native project and will require you to go through the app store to ensure everything works correctly.
`When in doubt, go through the app store.`

## Tools
* _CodePush _is a tool developed by Microsoft to quickly and easily manage and update your production React Native JavaScript bundles. It’s easy to setup, easy to use, and it’s free.
* _Fastlane_ helps automate many of the repetitive tasks that come along with building the native app.
* _ Bitrise and CircleCI_ are both great options once you’re ready to invest in total automation. They allow you to automate the build & deployment process of the native app. 

## Skim
* [react native at aws](https://aws.amazon.com/mobile/AWS-Amplify-landing-react-native/?trk=sm_a131L000005ixNSQAY&sc_medium=PAC-CSI-P|PS-GO|Non-Brand|Desktop|PA|Mobile%20Services|Amplify|US|EN|Text&s_kwcid=AL!4422!3!309006911200!p!!g!!react%20native&ef_id=EAIaIQobChMIssDZv73_3gIVvCCtBh0reA1vEAAYASAAEgKXZvD_BwE:G:s)

## Bookmark
* [apple developer account](https://developer.apple.com/)
* [google developer account](https://play.google.com/apps/publish/)
