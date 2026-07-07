Date: 07-07-2026

This is a quick guide to set up multiple RightOn sessions (usually play) for testing on one device. 

## The Issue - Multiple Tabs Don't Create Multiple Users:
We have recently made changes to the way we handle localStorage and subscriptions to more reliably maintain the GraphQL websocket and prevent crashes. The downside of these changes is that: **you can no longer use multiple tabs to run indpendent sessions.**

If you try to do this now, you will find that each tab reattaches to the first player that joined the game on the device, leading to multiple issues with scoring etc. 

## Recommended Approach (Browser Profiles):
While is is always possible to test using multiple devices or multiple browsers on the same device, this isn't the most efficient solution. Instead, we can set up browser profiles to provide dedicated, isolated sessions that we can run simulataneously on a single device. You can set up a few profiles easily and without having to create accounts, and then open up a separate window each user to join with. 

## Step-By-Step Guide:
I've created a Loom video that you can access here that walks you through the whole proces. 



I've also produced a step-by-step guide (for Chrome) that shows you the steps, below:



1. Open up the Profile Menu in Chrome and Select 'Manage Profiles' at the bottom.
<img width="2118" height="1646" alt="Screenshot 2026-07-07 at 3 34 08 pm" src="https://github.com/user-attachments/assets/65f46d2e-470e-4f81-a354-ea01ad69de1a" />



2. Select 'Add a new Profile'
<img width="2058" height="1668" alt="Screenshot 2026-07-07 at 3 34 19 pm" src="https://github.com/user-attachments/assets/4cfe7b5c-ba45-474c-80ae-3d44cdd34da5" />


