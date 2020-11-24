# chapter 1 - UI

## Build - use how widgets build together 

- widget tree 

> in flutter we always declare our UI by composing widegts together into a widget tree

bottom up 


Stateless Widget - that can have configuration properties, when the widgets build in the build method. immutable tahta cna never change . will not mutable state will always look the same 

Stateful Widgets - can define some mutable state , state is data may vary during the lifecycle of the widgets behavior of the widgets 

setState is were all the magic happens when we go set state is the flutter SDK triggers a rebuild of the widgets 
use setStae to rebuild your widgets 

underscore before method indicates a private method
private - accessible at file level , declaring intant that are not to be used outside by the file they declaring in, that private for internal use only, not visible with autocomplete

SizedBox() - fixed spacing between widgets 

Button is a widget , tappable , callback method call for us to perform some actions

RaisedButton
onPressed callBack - is optional , null is default

@required - use to debug error when no values added

assert - use to debug error before production

Chapter 2 - Firebase Auth http://console.firebase.google.com/
auth - giving access to a secure system based on the user credentials
     - access private data (user)
     - pre requisite to accessing user data 
local auth - use to get access that is already accessible to the device ex. unlocking phone with a passcode. to securely secure data on app can all local auth as layer or security. even phone is unlock stil need to unlock in app 
Remote auth - auth with a server which stores info about users and their data
firebase auth - use firebase as back end to store and sign in both user credentials and their data
            - realtime database cloud firebase to access users data 

anonymous 

```dart

class {
}

```