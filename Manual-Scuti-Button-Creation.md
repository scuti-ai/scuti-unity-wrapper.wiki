This Wiki describes how to create your own ScutiButton (such as for 3D view or NGUI).

1. Add ScutiButton to your desired gameObject using AddComponent. 

![image](https://user-images.githubusercontent.com/16213480/217674918-86a354c0-c86d-4b66-b970-557713a3ab0f.png)


2. Once the script is attached to the gameobject you must set the instances of Notification Icon, New Items and Button instances to prevent Null Reference Exception.
 
![image](https://user-images.githubusercontent.com/16213480/217674959-97fa6a08-27fc-40b1-8103-e39441d03eb6.png)

3. You must sure you have a Camera tagged as MainCamera and an EventSystem in the Scene
 
![image](https://user-images.githubusercontent.com/16213480/217674986-7c56f5a9-7602-4f62-b2f6-0d7497dea473.png)

 