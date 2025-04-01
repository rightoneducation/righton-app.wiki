This is a doc that summarizes the general architecture of our backend, as well as the code structure of `networking` our API layer. 

### `networking` - Summary:

The `networking` layer contains all API-level code that allows for contact with our backend on AWS. These API calls are organized by type into a series of `APIClients`, each containing all associated functions (for example, create/update/delete) for each of the different types. So, if you want to add a user, for instance, you can go to the `UserAPIClient` and use the `createUser` function to easily make that call. 

These `APIClients` are further abstracted by app into `CentralDataManagerAPIClient`, `HostDataManagerAPIClient`, and `PlayDataManagerAPIClient`. Doing so, allows for further organization, where developers only ever need to engage with a single APIClient (the respective data manager for the app they are working on) and they know that all possible API calls are contained within that. 

It should be noted that host/play don't have full adoption of these data manager api clients just yet, and still rely on the type-specific api clients in the code.

### `networking` - initialization:

The respective api clients are built out at the top of the app in `App.tsx` with: 

```
  const { apiClients, loading } = useAPIClients(
    Environment.Developing,
    AppType.CENTRAL,
  );
```

This establishes the required app and backend environments and then inits all classes that are required for each app. Not all apps use all APIClients so this makes sure that we are only init'ing the classes that we need. 

### `networking` - use:

Once the apiClients are init'd, you can make use of them throughout the app, by referencing the respective DataManager. If there are missing functions in the DataManager, feel free to add them there, importing any lower level APIClients necessary. 

In the frontend code, an oversimplified version of the syntax will look like this:

```
const user = apiClients.CentralDataManagerAPIClient.signUpUser();
```

However, as we have been talking about, we need to link the asynch calls that we are making here with local state (stored in Context). As such, the `CentralDataManagerAPIClient` is almost always deployed in a custom hook that wraps both the API calls and dispatch methods for updating state. A good example of this, is the `fetchElements` function [here](https://github.com/rightoneducation/righton-app/blob/dev/central_v2/src/hooks/useCentralDataActions.tsx):

```
 apiClients?.centralDataManager?.initQuestions().then((response) => {
    centralDataDispatch({ type: 'SET_IS_LOADING', payload: false });
    centralDataDispatch({ type: 'SET_RECOMMENDED_QUESTIONS', payload: response.questions });
    centralDataDispatch({ type: 'SET_MOST_POPULAR_QUESTIONS', payload: response.questions });
    centralDataDispatch({ type: 'SET_NEXT_TOKEN', payload: response.nextToken });
});
```

### Backend Architecture - Summary:

Our backend architecture has been consolidated into a minimal number of AWS services:

* S3 - static hosting of apps
* DynamoDB - databases for game related data
* AppSynch - GraphQL API to interact with DynamoDB tables
* Lambda - serverless functions (complex functions outside of GraphQL, secure 3rd party services (OpenAI))
* Cognito - User auth
* Amplify - Deployment service

That last service, Amplify, allows us to hold all of our backend code centrally in our `networking` folder, and then auto generate infrastructural code and deploy it to the cloud, all via CLI. 

All of this code lives in `networking/amplify`

### Backend Architecture - Environments:

As we have different development and production branches in our github repo, so do we have backend environments on AWS. These are as follows:

* main - our production backend. You should almost never be pushing to this. 
* dev - our development backend. Small backend changes can be deployed here quickly without fear of taking down our main app.
* test - if your task is going to break the backend, and you want to make sure your work doesn't impact other devs, use test to do breaking updates.

For most cases, you'll be working on `dev`. You can confirm this by running `amplify env list` in `networking` and noting the asterisk beside dev.

### Backend Architecture - Caution:

Firstly, when we are pushing to `amplify` we need to make sure we are working with a higher amount of caution than we might normally work with. While github is terrific at backups, Amplify and AWS have very little in the way of backups and you can definitely overwrite things without realizing it. Therefore, before running any amplify CLI commands, make sure you're really sure what is going to happen.

If you're note sure - just ping me and we can do it together!

### Backend Architecture - Use:

With that in mind, you can start working on the backend. The most common kind of task will be editing or adding models (thus updating or creating DynamoDB tables). This is done via the `graphql.schema` file.

Another task that you might be assigned is to create a nodejs Lmabda function. You can do this by running `amplify add function` in `networking` and then following the steps. 

Once you have completed your task, you can run `amplify push` to deploy the changes to the cloud. You can think of amplify as running very similarly to git here, where we make sure we've checked out the dev environment, make our changes, and then push them up to the cloud.

### Backend - Ripple Effects:

After making modifications to the backend, however, you'll also need to understand how they will impact the parsing functions that the networking layer users to mediate between the frontend and backend types. For example, if you add a new field to the User object, you'll need to make the necessary adjustments to UserParser.ts as well as any relevant interfaces (ex. IAWSUser, IUser).

Thus, backend tasks often involve fairly minor updates to the actual backend code, and then a host of updates in the `networking` layer to make sure that those changes are passed through our API layer properly.

