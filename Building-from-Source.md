Building Zavala requires a paid developer account because iCloud syncing is a
core part of its functionality.

```bash
git clone https://github.com/vincode-io/Zavala.git
```

You can locally override the Xcode settings for code signing
by creating a `DeveloperSettings.xcconfig` file locally at the appropriate path.
This allows for a pristine project with code signing set up with the appropriate
developer ID and certificates, and for dev to be able to have local settings
without needing to check in anything into source control.

Make a directory SharedXcodeSettings next to where you have this repository.

The directory structure is:

```
aDirectory/
  SharedXcodeSettings/
    DeveloperSettings.xcconfig
  Zavala
    Zavala.xcodeproj
```
Example:

If your Zavala Xcode project file is at:
`/Users/Shared/git/Zavala/Zavala.xcodeproj`

Create your `DeveloperSettings.xcconfig` file at
`/Users/Shared/git/SharedXcodeSettings/DeveloperSettings.xcconfig`

Then create a plain text file in it: `SharedXcodeSettings/DeveloperSettings.xcconfig` and
give it the contents:

```
CODE_SIGN_IDENTITY = Mac Developer
DEVELOPMENT_TEAM = <Your Team ID>
CODE_SIGN_STYLE = Automatic
ORGANIZATION_IDENTIFIER = <Your Domain Name Reversed>
PROVISIONING_PROFILE_SPECIFIER =
```

Set `DEVELOPMENT_TEAM` to your Apple supplied development team.  You can use Keychain
Access to [find your development team ID](Finding-Your-Development-Team-ID).
Set `ORGANIZATION_IDENTIFIER` to a reversed domain name that you control or have made up.
Note that `PROVISIONING_PROFILE_SPECIFIER` should not have a value associated with it.

You will also have to configure an iCloud container for your app. To do so, go to 
the Zavala target's "Signing & Capabilities" tab. Scroll down to the iCloud section. You 
should see a checkbox with the name of the iCloud container in red text. Click the "+"
button below that and enter the iCloud container name shown in red in the dialog. After 
adding it, Xcode may have updated your `Zavala.entitlements` file. Discard those changes
if that happens.

You can now open the `Zavala.xccodeproj` in Xcode.

If you have any problems, we will help you out in [Discussions](https://github.com/vincode-io/Zavala/discussions).

_Originally written for the [NetNewsWire](https://github.com/Ranchero-Software/NetNewsWire) project._