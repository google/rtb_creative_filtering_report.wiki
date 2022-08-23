# Context

This automation accesses the following APIs via Apps Scripts:

- [Ad Exchange Buyer API II](https://developers.google.com/authorized-buyers/apis/reference/rest)
- [Realtime Bidding API](https://developers.google.com/authorized-buyers/apis/realtimebidding/reference/rest)

The usage quota for these APIs are managed by a GCP project which is automatically created and linked to the host spreadsheet. This is usually transparent for the user, but if you are using this solution with an account from **Google Workspace**, then your company may have policies in place that make the deployment of this solution more complicated.

But worry not! This guide will help you in either case.

# The easy method

When you run **Load creative metrics** for the first time, take a look at the **Status Log** and you should have an error message as below:

![image](https://user-images.githubusercontent.com/22512995/186282511-9152b33d-ebd7-448d-bf76-86ec5039a2e8.png)

Copy the url there and open on another browser tab. If there are no policies preventing the usage of default projects, you'll land on a page like this one:

![image](https://user-images.githubusercontent.com/22512995/186282665-3a86ae09-0c89-41bf-ae73-65df115c73ce.png)

Just click the blue **ENABLE** button and you're good to go.
Repeat the same process for the Realtime Bidding API.

