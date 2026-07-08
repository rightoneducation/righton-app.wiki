Date: 07-08-2026

This is a quick guide to set up multiple RightOn sessions (usually play) for testing on one device. 

## The Issue - Multiple Tabs Don't Create Multiple Users:
We have recently made changes to the way we handle localStorage and subscriptions to more reliably maintain the GraphQL websocket and prevent crashes. The downside of these changes is that: **you can no longer use multiple tabs to run indpendent sessions.**

If you try to do this now, you will find that each tab reattaches to the first player that joined the game on the device, leading to multiple issues with scoring etc. 

## Recommended Approach (Browser Profiles):
While it is always possible to test using multiple devices or multiple browsers on the same device, this isn't the most efficient solution. Instead, we can set up browser profiles to provide dedicated, isolated sessions that we can run simulataneously on a single device. You can set up a few profiles easily and without having to create accounts, and then open up a separate window each user to join with. 

## Step-By-Step Guide:
I've created a Loom video that you can access here that walks you through the whole proces. 

https://www.loom.com/share/b57142ddc08a43b2b19fdfabc033f02e


I've also produced a step-by-step guide (for Chrome) that shows you the steps, below:



1. Open up the Profile Menu in Chrome and Select 'Manage Profiles' at the bottom.
<img width="600px" height="auto" alt="Screenshot 2026-07-07 at 3 34 08 pm" src="https://github.com/user-attachments/assets/65f46d2e-470e-4f81-a354-ea01ad69de1a" />



2. Select 'Add' to create a new profile
<img width="600px" height="auto" alt="Screenshot 2026-07-07 at 3 34 19 pm" src="https://github.com/user-attachments/assets/4cfe7b5c-ba45-474c-80ae-3d44cdd34da5" />

3. Select 'Stay Signed Out' to ensure the profile isn't associated with any Google Accounts:
<img width="600px" height="auto" alt="Screenshot 2026-07-07 at 3 34 27 pm" src="https://github.com/user-attachments/assets/10bf4734-826b-4640-9697-077511a4ffc4" />

4. Fill in the name and choose a unique color (helpful when opening multiple windows):
<img width="600px" height="auto" alt="Screenshot 2026-07-07 at 3 34 52 pm" src="https://github.com/user-attachments/assets/5d21d711-f1c3-4da3-abdb-11e8d6f50f72" />

5. Repeat Steps 1-4 to set up as many unique profiles as needed.

6. To begin testing, right-click/long press the Chrome icon and click on each profile you have created to open a new window for that user.
<img width="600px" height="auto"  alt="Screenshot 2026-07-07 at 3 35 05 pm" src="https://github.com/user-attachments/assets/42b81ef4-6ed6-4916-b13a-d2bb07dac4a7" />


<img width="600px" height="auto"  alt="Screenshot 2026-07-07 at 3 36 47 pm" src="https://github.com/user-attachments/assets/805f1d81-0491-4610-ba8c-a92e9065fd85" />

7. You can now open an instance of central, launch a game, and use these windows as your test players. Note in the below screenshot, each test user has joined the game successfully and there are no instances of some windows reattaching to other users. 

<img width="600px" height="auto" alt="Screenshot 2026-07-07 at 3 38 59 pm" src="https://github.com/user-attachments/assets/9e328fb2-104e-411c-8a6f-751b6f484ea8" />




