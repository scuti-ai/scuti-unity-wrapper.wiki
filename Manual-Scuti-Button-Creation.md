This Wiki describes how to create your own ScutiButton (such as for 3D view or NGUI).

**Short Answer:**
1. Add ScutiButton to your desired gameObject using AddComponent. 

![image](https://user-images.githubusercontent.com/16213480/217674918-86a354c0-c86d-4b66-b970-557713a3ab0f.png)


2. Once the script is attached to the gameobject you must set the instances of Notification Icon, New Items and Button instances to prevent Null Reference Exception.
 
![image](https://user-images.githubusercontent.com/16213480/217674959-97fa6a08-27fc-40b1-8103-e39441d03eb6.png)

3. You must sure you have a Camera tagged as MainCamera and an EventSystem in the Scene
 
![image](https://user-images.githubusercontent.com/16213480/217674986-7c56f5a9-7602-4f62-b2f6-0d7497dea473.png)

 
**Long Answer**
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
