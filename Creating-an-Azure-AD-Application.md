# Foreword

Should any part of this documentation be outdated/broken, please follow [Microsoft's guide](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app#register-an-application) on how to do this.

This wiki page will try to simplify things a lot, using screenshots to make it easier to understand.

# Creating App registration

1. [Sign in to Azure](https://portal.azure.com/) with an account that has enough permissions to create apps and assign permissions. Usually the default admin account is more than sufficient.

2. Browse to Azure Active Directory by searching it in the search bar

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/12eae54e-8540-4cb6-9c5a-7c2e6fc0353a)

3. Click on App registrations and hit New registration

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/fe51ddac-70fa-46be-b698-79cb3fa6b3d8)

4. Give it a name and leave the rest default, click on Register.

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/943d4999-3a56-48cd-9e94-70bacdf030a3)

5. Take note of the application ID and tenant ID, you will need those later. Finally click on Add a certificate or secret.

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/669638d2-e810-49ef-9697-65d8846b37ec)

# Creating a secret

1. Click on New secret, give it a name and click on Add

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/048fcc7b-5314-4173-9e53-ad579ca62c0d)

2. Make sure you copy your secret! This will only show once. Forgot your secret? No worries, redo the above steps to create a new secret.

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/de031f15-822c-4630-974e-cdf8af9c35ef)

# Assign API permissions

1. Next go to API permissions, click on Add permission, Microsoft Graph and click on Application.

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/b4f9d60c-dbf3-4a6a-bf1d-4441c4932473)

2. Check the GitHub repo readme file and add all the permissions that are required.

3. Once you have added all the permissions you will need to consent them. Click Gran admin consent for ... , the click yes.

![image](https://github.com/JeshuaEdgar/gal-sync-graph/assets/67895779/da44858c-e144-47dd-a7de-2e68cd766891)

***

You now have registered an application! Make sure you collect the details and store them in a safe location (something like a password manager)
