### Used API
-----------------------------------------------------------------------------------------------------------------
### Clarifai
-----------------------------------------------------------------------------------------------------------------
The applications opens with a button to click the image.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/1.png)

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/2.png)

The Clicked image is stored in the device.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/3.png)

Once the image is stored the app directs to the new activity with a button which takes input to the Clarifai API.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/4.PNG)

The Clarifai API asks for selection from the app.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/5.png)

Once the image is updated, the Clarifai API reads the image and detects the image. 

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-5/Documentation/6.png)

Key Challenge:
The output of the Clarifai API is stored in the ViewBag, when tried to take this output as an input to shopping API,unable to feed it to the Shopping API as it takes the text from the user but it is difficult to extract only particular text from the viewbag 