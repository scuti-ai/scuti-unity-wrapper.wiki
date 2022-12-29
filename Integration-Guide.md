## Request Access
1. Request Access to Scuti by visiting [scuti.store](https://www.scuti.store/#/register-gamemaker)
2. You will receive an e-mail once you have been granted access.


## Create Scuti Account
1. The email invite will have a link to our dashboard. Click that link to create your account. 
2. Enter in your email/password:
<img width="1440" alt="Register0 (1)" src="https://user-images.githubusercontent.com/16213480/75073802-7b251e80-54b7-11ea-8341-c9d1be70fda4.png">

3. Add your business details which will be used for tax purposes on any revenue you generate. 
<img width="1440" alt="Setup1 (2)" src="https://user-images.githubusercontent.com/16213480/75078736-b4638b80-54c3-11ea-965f-062118635c0c.png">
4. Add your first game to the Scuti Dashboard. 
<img width="1440" alt="Games-AddGame1" src="https://user-images.githubusercontent.com/16213480/75078782-d3fab400-54c3-11ea-9d66-5385e36107e0.png">

5. Record your game's assigned AppId
![image](https://user-images.githubusercontent.com/16213480/75078838-f8569080-54c3-11ea-9b38-b9903abd3063.png)

## Project Integration
1. Add the Unity SDK to your project using Unity Package Manager. Here are Unity's [instructions for adding packages from Github](https://docs.unity3d.com/Manual/upm-ui-giturl.html).  Here is the URL to use: https://github.com/scuti-ai/scuti-unity-wrapper.git    You can add #Staging to the end to point to our test environment or leave it pointing to the main branch for production.
2. Settings panel should automatically appear after you import the package. You can also revisit the settings page by opening Scuti->Configuration in the top panel of Unity.  Enter your AppId in the settings panel.

![image](https://user-images.githubusercontent.com/16213480/75078906-26d46b80-54c4-11ea-8ca9-4636f9c1d3d4.png)

3. Hit Save Configuration
4. Open your game's store scene or prefab. Click the 'Create Scuti' button. This will add the Scuti store to your project. You can then position this prefab wherever you need in the scene or menu. 
5. The last step is setting up the currency exchange which can either be done by the client or on the server. We recommend the server integration to prevent hacking. 

## Updating the SDK
Unity does not give the option to automatically update from GitHub. Instead they say you must either re-add the SDK to the project (simply remove the SDK and then add it back from within the package manager). Or you can manually update the version number in the manifest.json. 

## Server-Side Currency Award Integration

We recommend server integration for security purposes. To completed the server integration follow these steps:

1. COMING SOON!


## Client-Side Currency Award Integration

We recommend server integration for security purposes.  If that is not an option then here are the client-side currency reward instructions:

Add a listener for any Scutis exchanged. Ensure you only add this once. It is best to add it in a location that will always be available and listening while the Scuti store is active (a menu controller for instance). 


`ScutiSDK.Instance.OnCurrencyExchanged += OnScutisExchanged`

`private void OnScutisExchanged(int amount)
{
   // award currency here
}`

## Testing

Once you have followed the steps above you can test by running your application and navigating to the Scuti button in your UI. Click the button and the Scuti Store should take over the screen. 
