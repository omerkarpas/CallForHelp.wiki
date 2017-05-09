Welcome to the CallForHelp wiki!

the program is written in C# using WinForms technology.
for SMS we use Twillo API's
Twillo is 3rd party site which is NOT free

## **Changing people picture**:

All images of people start with the name "alert_family_UI_p1_xxxxx.png"

The images are located under the Resources folder in the solution.

Hover, selected and disabled capabilities are all implemented as part of the changed images them-self so you will need to update all pictures.


## **App.Config**
You need to set all values in the App.config in order for it to work
    <add key="TwilloNumber" value="" />
    <add key="AccountSid" value="" />
    <add key="AuthToken" value="" />
    <add key="Helper1Number" value="" />
    <add key="Helper2Number" value="" />
    <add key="Helper3Number" value="" />
    <add key="Helper4Number" value="" />
    <add key="Helper4Number" value="" />
    <add key="DefaultRingState" value="True" />
    <add key="DefaultSmsState" value="False" />