
**Using Mistral AI in ChatAir**

It’s easy to setup **ChatAir** for using with **Mistral AI**( <https://mistral.ai/> ).Here is a quick guide.


**Get a Mistral AI account**

You can sign up from <http://mistral.ai/> . **ChatAir** works with any endpoint that has a compatible OpenAI protocol.

Once you have an account, go to <https://console.mistral.ai/user/api-keys/> to create an API key.

![image](https://github.com/user-attachments/assets/8dca2c36-9ae0-4a21-bac6-faaf1badaaa3)


**Add a custom model in ChatAir:**

Enter **ChatAir** and create a new custom model as follow:

1.Click the settings button and then click "API Server Settings";
![b1](https://github.com/user-attachments/assets/c158659a-3d0e-444d-b6f4-ea94e7e3c61a)

![image](https://github.com/user-attachments/assets/5d5cb0c9-5c72-42c0-8b1f-0df0d3f77868)


2.Click “API Server”, enter the exact endpoint from the API document: <https://api.mistral.ai/v1/chat/completions> Click the confirmation button, and it will automatically return to the "API Server Settings" menu after it is correct;

![image](https://github.com/user-attachments/assets/cd3c4146-3275-4765-b563-6ed88f2199af)

3.Click “API Key”, enter the API key from **Mistral AI**. After clicking the Confirm button, it will automatically return to the "API Server Settings" menu;

![image](https://github.com/user-attachments/assets/f22f530a-3832-47ed-8fb4-acb2be5e3ccb)

4.Return to the **ChatAir** homepage, click on the dialog box and then click on the avatar to enter the chat settings;

![a2](https://github.com/user-attachments/assets/da801eaa-a522-4d76-b2ae-44b284e9f755)

5.Click "AI Model" and select "Custom Model";

![a3](https://github.com/user-attachments/assets/30fec12c-1490-4782-b7c3-ddd13270713c)

6.Click "Custom Model", enter model ID: **mistral-tiny**, and click the confirm button to automatically return to the chat settings page;

![b5](https://github.com/user-attachments/assets/03ac1c16-2cb0-404d-96ba-9a6750502a31)

7.Return to the **ChatAir** homepage, click on the dialog box, and send the chat content to test the conversation.

![a4](https://github.com/user-attachments/assets/96596dc7-ce09-4621-8d9c-27abd9cc4ab2)

**Other Compatible API Endpoints**

For other services that are also compatible with the OpenAI protocol, you can follow similar steps by simply replacing the corresponding Chat Completions API URL. Here are the addresses for some other services:

* **xAI:** **https://api.x.ai/v1/chat/completions**
* **OpenRouter:** **https://openrouter.ai/api/v1/chat/completions**