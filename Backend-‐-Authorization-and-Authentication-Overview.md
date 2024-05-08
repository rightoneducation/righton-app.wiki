**Guiding Principles:**
Authentication/authorization has been set up per the following priorities:

1. Separation of authentication and authorization - Authentication has been set up so that it occurs at the moment the user loads the app. There should be no interaction with the app that doesn't involve some form of auth role (even if that is just a guest). On the other hand, authorization is implemented as close the specific API request as possible, right in the graphql request itself. This is done to ensure that authorization is provided as explicitly as possible on a request-by-request basis. 
2. Leaning on default Amplify configurations and cli - This setup is done with none use of the Amplify console. Backend updates have been performed so that everything is centralized within our `networking` codebase and can be configured via `amplify cli`. This means that there should be a single source of truth for configuration. Configuring `auth` here is done via: 
     - `amplify update auth`
     - `amplify update api`
     - `graphql.schema`
    
**Authentication:**

Authentication is provided via IAM and Cognito User Pools, depending on the type of user. Here is a breakdown of the user types currently supported:

1. Unauthenticated Teachers - These are teachers that haven't logged in but simply want to play pre-existing games. When `amplify add auth` is added, an unauthorized IAM role is created automatically and we use this to provide limited read access to `GameTemplates`,`QuestionTemplates` and `GameQuestions`.

3. Authenticated Teachers - These are teachers that have logged in via either a username/password or Google OAuth. These user are authenticated via a Cognito User Pool.

4. Students - Students are given the same limited access to `GameSession` objects that Unauthenticated teachers have. Currently, this is done via the same IAM role but will ultimately need to be transitioned to a User Pool when we begin to integrate student accounts. 


**Authorization:**

Authorization for the above user types is controlled via `graphql @auth` directives. It breaks down as follows:

`GameTemplates/QuestionTemplates`:
```
@auth(
  rules: [
    { allow: public, operations: [read], provider: iam  },
    { allow: private, operations: [read, create, update, delete], provider: userPools  }
  ]
)
```

`GameSession` etc:
```
@auth(
  rules: [
    { allow: public, operations: [read, create, update], provider: iam  },
    { allow: private, operations: [read, create, update, delete], provider: userPools }
  ]
)
```

`IAM` and `userPool` authentication is separated to limit access for students and unauthenticated teachers from authenticated teachers. 

**Implementation:**
Authentication is spun up on iniitialization of the APIClient as soon as the app is started:

```
  this.configAmplify(awsconfig);
    this.authEvents(null);
    this.authListener();
  }

  configAmplify(awsconfig: any) {
    Amplify.configure(awsconfig);
  }

  authEvents (payload: any) {
    if (!payload) {
      this.isUserAuth = false;
      return;
    }
    switch (payload.event) {
      case 'signedIn':
      case 'signInWithRedirect':
        this.isUserAuth = true;
        break;
      default:
        this.isUserAuth = false;
        break;
    }
  }

  authListener() {
    Hub.listen('auth', ({ payload }) => {
      this.authEvents(payload);
      }
    );
  }
  ```
  
This establishes a subscription to `auth` events via `Hub` so that when a user calls `signIn` or `SignInWithRedirect` on `aws-amplify/auth`, the auth listener will trip and the UI will respond accordingly. Until that point, unauthenticated access is provided by default. 