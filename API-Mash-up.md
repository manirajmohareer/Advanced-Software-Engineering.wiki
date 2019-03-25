USED APIS
________________________________
1. Gmail Login
2. Facebook Login
3. Youtube Data API
4. Google Translate
_________________________________

Screenshots/Flow

Initially login page appears with the conventional Login and the APls provide Login Functionality with the gmail and facebook accounts.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/login.PNG)

**Logging in with Google credentials.**
![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/gmail%20login.PNG)

**Logging in with Facebook credentials.**
![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/facebook%20login.PNG)

Once logged in with any of the above APIs, user can search videos using particular key word.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/Search.PNG)

Along with Searching, user can translate the keyword to multiple languages by selecting them from selection bar.

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/translate%20languages.png)

Sample English-Hindi Translation

![](https://github.com/manirajmohareer/Advanced-Software-Engineering/blob/master/Lab-Assignment-3/Documentation/after%20translate.png)

Key Challenges:
The response of the Youtube API request is the JSON response. This response is not structured when we use different key words. For some keywords like "prank" and "funny cats" ,it was easy to get the video Ids and embedd to the page. For some JSON responses need to use the regular expression to identify the id pattern.




