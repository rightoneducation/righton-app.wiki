## GraphQL Subscriptions

What are subscriptions?

### Resources
* [Apollo docs for Subscriptions](https://www.apollographql.com/docs/react/data/subscriptions/) <br>
* [GraphQL Subscriptions with React and Apollo Client](https://www.youtube.com/watch?v=Bf3k7zH0I6w) <br>
* [Real-time data with AWS AppSync (GraphQL Subscription | Serverless Framework | AWS Amplify)](https://www.youtube.com/watch?v=-62uIxpInvg) <br>
* [Subscribe to data using AWS Amplify GraphQL client](https://docs.amplify.aws/lib/graphqlapi/subscribe-data/q/platform/js/)

### Testing real-time data with AWS AppSync 

Guide to testing real-time data with AWS AppSync for the RightOn Web App

1. Log-in to RightOn AWS console and search for AppSync

<img width="943" alt="Screen Shot 2022-04-27 at 11 16 22 AM" src="https://user-images.githubusercontent.com/70814349/165820728-55c7bf6a-f36a-46cc-86c8-f93aba9b3903.png">


2. Select mobilebackend-dev.

<img width="491" alt="Screen Shot 2022-04-27 at 11 16 42 AM" src="https://user-images.githubusercontent.com/70814349/165820816-d4176514-f2ac-46fe-8551-8b817642dc53.png">


3. Select "Queries" form the sidebar.

<img width="300" alt="Screen Shot 2022-04-27 at 11 17 23 AM" src="https://user-images.githubusercontent.com/70814349/165820893-30feb6e2-6aee-449d-a800-e57c78cc3832.png">


4. Select "Mutation" from the explorer drop down and click the "+" to add it.

![Screen Shot 2022-04-28 at 11 26 39 AM](https://user-images.githubusercontent.com/70814349/165821796-5bc86f73-e2bf-4bca-b90f-1e7baf508a6c.png)


5. Select a game session field mutation to add with its required inputs using an existing sample game ID.
* Sample Game ID to use 08d19de5-6a49-4153-b3fc-998d783116c5 <br> 
* Copy paste this ID into the "id*" input field in the purple text.

![Screen Shot 2022-04-28 at 11 28 47 AM](https://user-images.githubusercontent.com/70814349/165822223-8795ff15-416d-4ac0-8d27-e79d9e63c470.png)


6. Copy the existing AWS console URL from the page you're currently on into a new browser tab.
* In your new AWS query tab - select "Subscription" from the explorer drop down and click the "+" to add it.

![Screen Shot 2022-04-28 at 11 32 55 AM](https://user-images.githubusercontent.com/70814349/165822632-92d3072c-40cb-45a1-a878-8e42761ed1d5.png)


7. In your new tab with the subscription query added, select the corresponding game session field and select the fields you've taken as inputs from the Mutation query in your previous console tab. 

![Screen Shot 2022-04-28 at 11 34 40 AM](https://user-images.githubusercontent.com/70814349/165823275-64ec7a17-d4ff-49e6-8f97-4231d77158e5.png)


8. Click the "play" button above your subscription - this starts the subscription to listen for any updates.

![Screen Shot 2022-04-28 at 11 38 16 AM](https://user-images.githubusercontent.com/70814349/165823370-6f30f7e7-8719-4e5c-a315-06a4c1803b5a.png)


9. Direct yourself back to your AWS tab with your mutation query in place. Select a new "isPhaseOne" field from the dropdown.

![Screen Shot 2022-04-28 at 11 40 11 AM](https://user-images.githubusercontent.com/70814349/165823671-836a0899-003b-43e0-b091-a85ac584d491.png)


10. Click "Play" in your mutation explorer. You will see the data response with which phase you have chosen on the far right column.

![Screen Shot 2022-04-28 at 11 41 59 AM](https://user-images.githubusercontent.com/70814349/165824097-2b31c749-912b-40a6-bafd-d15edf779724.png)


11. Direct yourself to the AWS console tab with your subscription running and you'll see the "isPhaseOne" field reflecting the status change in real-time!. You can continue to change the status and click play on your mutation query, and each time you view the subscription tab, that updated change will be reflected. This is a subscription listening for real-time changes anytime new information is added or updated.

![Screen Shot 2022-04-28 at 11 45 28 AM](https://user-images.githubusercontent.com/70814349/165824500-f3fb41ea-ac73-4abc-abe8-22c9708f5ab7.png)


