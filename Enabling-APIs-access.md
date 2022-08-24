# Context

This automation accesses the following APIs via Apps Scripts:

- [Ad Exchange Buyer API II](https://developers.google.com/authorized-buyers/apis/reference/rest)
- [Realtime Bidding API](https://developers.google.com/authorized-buyers/apis/realtimebidding/reference/rest)

The usage quota for these APIs are managed by a GCP project which is automatically created and linked to the host spreadsheet. This is usually transparent for the user, but if you are using this solution with an account from **Google Workspace**, then your company may have policies in place that make the deployment of this solution more complicated.

But worry not! This guide will help you in either case.

# The short way around

When you run **Load creative metrics** for the first time, take a look at the **Status Log** and you should have an error message as below:

![image](https://user-images.githubusercontent.com/22512995/186282511-9152b33d-ebd7-448d-bf76-86ec5039a2e8.png)

Copy the url there and open on another browser tab. If there are no policies preventing the usage of default projects, you'll land on a page like this one:

![image](https://user-images.githubusercontent.com/22512995/186282665-3a86ae09-0c89-41bf-ae73-65df115c73ce.png)

Just click the blue **ENABLE** button and you're good to go.

Repeat the same process for the **Realtime Bidding API**.

# The long way around

If you get any errors with the other approach, you'll need to create and manage your own GCP project to get access to the APIs. 

Please consult within your organization on the best practices for creating GCP projects, as naming, folder, billing and other standards may apply. If you do not have permissions to create new projects, reach out for the team that manages GCP to create this project for you.

Keep in mind that these APIs, their usage and creating a GCP project in the way described here will **not** incur in any costs for you or your organization.

## Creating a GCP project

Start by visiting [Google Cloud Console](https://console.cloud.google.com/). After logging in, you'll probably be greeted with the dashboard screen, that shows all your projects.

![image](https://user-images.githubusercontent.com/22512995/186284325-3fccceba-6a49-4007-97b0-ac36f5dd6e4e.png)

From here, click on the project selector on the top bar, and click on **New project**

![image](https://user-images.githubusercontent.com/22512995/186284445-b0cf10be-a493-4451-bdac-a9198dfed14a.png)

Here, you'll need to fill some information such as project name, location folder, etc.

Fill everything needed and create the project. You may need to use the project selector again to switch to the newly created project.

As soon as that's done, we'll set up the OAuth Consent Screen. This is the screen that will show up to ask for your authorization when you run the solution's functions inside the spreadsheet.

To do that, use the product navigator to find it inside **Apis and Services**:

![image](https://user-images.githubusercontent.com/22512995/186286804-4ef7abf9-0609-4e88-9fad-406bff02d943.png)

Feel free to set it up as **Internal**, as only people from your organization will be using it:

![image](https://user-images.githubusercontent.com/22512995/186285221-a1b3fbd1-d09c-4423-9031-6c213b2113d0.png)

On the next screen, you'll need to set the following fields:
- **App Name:** Can be any name you like, this is what will be displayed on the auth screen inside the spreadsheet.
- **User support email:** Your own email.
- **Developer contact information > emails:** Also your email.

From there, you'll be asked for optional additional scopes, which are not needed, so leave them blank.

Since we're already here, let's go ahead and enable all the required APIs. From the menu in the left, go to **Library**

![image](https://user-images.githubusercontent.com/22512995/186285736-4c36652b-28ed-4f99-b889-ea3d4416b64a.png)

We'll search and enable:
- **adexchangebuyer.googleapis.com**
- **realtimebidding.googleapis.com**

![image](https://user-images.githubusercontent.com/22512995/186285844-46835f32-7391-4684-8220-f62234a2f17b.png)

Last step is getting the **project number**, that can be found at any time by using the three-dot menu on the top right corner of the screen, and clicking in **Project settings**:

![image](https://user-images.githubusercontent.com/22512995/186285984-74148571-a283-476b-9e07-41033f0b077e.png)

Please copy this **Project Number** as we'll need it in the next step.

![image](https://user-images.githubusercontent.com/22512995/186287011-e3f8d1a5-a7db-46cc-a302-15aab51873bf.png)

## Linking your new GCP project with the spreadsheet

With the **Project Number** in hand and the APIs enabled, the next step is to instruct the spreadsheet to use this project.

For that, go to the spreadsheet, and in the top menu, navigate to **Extensions > AppsScript**:

![image](https://user-images.githubusercontent.com/22512995/186286194-a1749a28-c221-4c5b-af19-6fda8c8019f2.png)

There you'll be able to see all the code from this repository deployed inside of the spreadsheet. 

Click on the cog on the left menu to access project settings.

From there, scroll down a bit to find the **Google Cloud Platform (GCP) Project** section:
![image](https://user-images.githubusercontent.com/22512995/186286413-66a7c6eb-9cc8-436e-a922-308cd02a4b6e.png)

Click on **Change Project**, paste in your **Project Number** and you're good to go!

![image](https://user-images.githubusercontent.com/22512995/186287072-4e45a39c-785f-43ae-90f9-7e0ab0f11784.png)


