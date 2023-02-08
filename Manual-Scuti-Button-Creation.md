You can use the script ScutiButton.cs in NGUI, to do that you must click add component button in the gameobject of the button to add the Script to it
 
once the script is attached to the gameobject you must set the instances of Notification Icon, New Items and Button instances to prevent Null Reference Exception.
 
You must sure you have a Camera tagged as MainCamera and an EventSystem in the Scene
 
 

If you want to write your own scuti button sctipt you should know, to open the store you have to create a function that must be called on button pressed, this function should call ScutiSDK.Instance.LoadUI();
`using UnityEngine;`
`using Scuti;`
``
`public class MyScutiButton : MonoBehaviour`
`{`
    `public void OnClick()`
    `{`
        `ScutiSDK.Instance.LoadUI();`
    `}`
`}`

You can take as base the code of ScutiButton.cs to write your own:
if you want to have notifications for New Items and for Rewards you should create variables to have instances of the gameobjects
`public GameObject NotificationIcon;`
`public GameObject NewItems;`
`public GameObject Button;`

at Start you should check if there is any Reward or new items
`public void Start()`
`{`
    `if (ScutiNetClient.Instance != null)`
    `{`
        `if (ScutiNetClient.Instance.IsInitialized && ScutiNetClient.Instance.IsAuthenticated)`
        `{`
            `CheckRewards();`
        `}`
        `else`
        `{`
            `ScutiNetClient.Instance.OnAuthenticated += CheckRewards;`
        `}`

        `if (ScutiNetClient.Instance.IsInitialized)`
        `{`
            `CheckNewOffers();`
        `}`
        `else`
        `{`
            `ScutiNetClient.Instance.OnInitialization += CheckNewOffers;`
        `}`
    `}`
`}`

`private async void CheckNewOffers()`
`{`
    `var stats = await ScutiAPI.GetCategoryStatistics();`
    `NewItems?.SetActive(false);`
    `if (stats != null)`
    `{`
        `if (stats.NewOffers.HasValue && stats.NewOffers.Value > 0)`
        `{`
            `NewItems?.SetActive(true);`
        `}`
    `}`
`}`

`private async void CheckRewards()`
`{`
    `var rewards = await ScutiAPI.GetRewards();`
    `foreach (var reward in rewards)`
    `{`
        `if (reward.Activated == false)`
        `{`
            `NotificationIcon.SetActive(true);`
            `return;`
        `}`
    `}`
    `NotificationIcon.SetActive(false);`
`}`

and create the handler of the button
`public void OnClick()`
`{`
    `ScutiSDK.Instance.LoadUI();`
    `NotificationIcon.SetActive(false);`
`}`
