This is a companion document to the broader: [Backend ‐ Authentication and Authorization Overview](https://github.com/rightoneducation/righton-app/wiki/Backend-%E2%80%90-Authentication-and-Authorization-Overview). While that document laid out the _**why**_ of our auth strategy, this document lays out the _**how**_. 

Before getting into the steps required to set up the Auth, we can note a few things:

> 1. We want to provide different access to resources for users that have signed in and for users that have not signed in.
> 2. We want to enable users to use Google federated sign in to provide authentication
> 3. Federated Sign-In via Google automatically uses User Pools as its means of authentication. Therefore, we can use User Pools for both Google OAuth2 and manually signed in users. 
> 4. IAM automatically generates an `unauth` role. We can use this role to provide a different (more restricted) level of access to resources. 

In summary, if we can set up both User Pools and IAM authentication, we can provide the differing levels of access we need for the different types of users that will access our account.

The remainder of this document outlines how to set up these authentication and authorization steps throughout our apps. This document has been organized into three parts: 

> 1. Authentication
> 2. Authorization

**Authentication:**

* We have upgraded `amplify` from v5 to v6. This has involved some minor syntax rewrites that were incorporated in this PR: [[Networking] - Upgrade Amplify v5 to v6 #1059](https://github.com/rightoneducation/righton-app/pull/1059)
* To begin, we run `amplify add auth` and follow this guide to set up auth with both user pools and IAM. At this point, we can also configure our Google OAuth settings. This is all done following this article: [Amplify Docs - React - Add social provider sign-in](https://docs.amplify.aws/gen1/react/build-a-backend/auth/add-social-provider/)
* We also need to configure our AppSynch API to grant access to these types of authentication. To do this, we run `amplify api update` and select `Authorization` configuration. We then set `IAM` as our default (as most users will be unauth initially) and then set `User Pools` as a secondary (so that signed in users can access the API as well).
* We authenticate via the `unAuth` role on an app-by-app basis via the `AuthAPIClient` in the `networking` layer. To do this, we use a custom Hook via `  const { apiClients, loading } = useAPIClients(Environment.Developing);` in the respective `App.tsx` file. This will automatically provide `unAuth` authentication via `IAM` during initialization. 
* `AuthAPIClient` provides all necessary `auth` related functions (including both user and Google OAuth User Pool Sign In) and also includes an auth event listener via AWS `Hub` to respond to `User Pool` sign in. 

At this point, we have set up authorization via IAM and User Pool and configured our apps via the `AuthAPIClient` to provide the proper credentials on startup and during gameplay. We now need to consider Authorization.

**Authorization:**

* Authorization involves the granting of privileges based on the differing roles above. This will be done primarily via the `graphql.schema` file. 
* As was mentioned in the [Overview document](https://github.com/rightoneducation/righton-app/wiki/Backend-%E2%80%90-Authentication-and-Authorization-Overview), we will use the `@auth` directive to establish the different authorization patterns on a field-by-field basis. Again, these are:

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

In addition, any custom defined mutations, queries and subscriptions also need the `@auth` directive, but operations are not specified per Amplify docs. This looks like:

```
type Mutation {
  createGameSessionFromTemplate(input: CreateGameSessionFromTemplateInput!): String 
  @function(name: "createGame-${env}") 
  @auth(
    rules: [
      { allow: public, provider: iam  },
      { allow: private, provider: userPools }
    ]
  )
}
```

```
type Subscription {
  onGameSessionUpdatedById(id: ID!): GameSession
    @aws_subscribe(mutations: ["updateGameSession"])
    @auth(
      rules: [
        { allow: public, provider: iam  },
        { allow: private, provider: userPools }
      ]
    )
  onTeamMemberUpdateByTeamId(teamTeamMembersId: ID!): TeamMember
    @aws_subscribe(mutations: ["updateTeamMember"])
    @auth(
      rules: [
        { allow: public, provider: iam  },
        { allow: private, provider: userPools }
      ]
    )
  onTeamCreateByGameSessionId(gameSessionTeamsId: ID!): Team
    @aws_subscribe(mutations: ["createTeam"])
    @auth(
      rules: [
        { allow: public, provider: iam  },
        { allow: private, provider: userPools }
      ]
    )
  onTeamDeleteByGameSessionId(gameSessionTeamsId: ID!): Team
    @aws_subscribe(mutations: ["deleteTeam"]) 
    @auth(
      rules: [
        { allow: public, provider: iam  },
        { allow: private, provider: userPools }
      ]
    )
}
```

* Additionally, our Lambda function for `createGame` also needs to be configured to be granted access to our API resources. We do this by running `amplify function update` and selecting `resources`. We can then select the API and then select `Mutations` and `Queries` as the Lambda function needs both to operate.
* This will ensure that an Execution Role is provided to the Lambda function (based on IAM) that wil provide authorization during compute. However, I've found we need to explicitly tell Amplify about this role. We do this by creating `amplify/backend/function/<FUNCTION_NAME>/custom-resources.json` and populating it with:

```
{
  "adminRoleNames": [
     "<ExecuationRoleName>-${env}"
  ]
}
```

This is buried in the amplify docs here: [Customize authorization rules ](https://docs.amplify.aws/gen1/react/build-a-backend/graphqlapi/customize-authorization-rules/#use-iam-authorization-within-the-appsync-console)

*Finally, if we run into authorization issues (we start seeing 'Unauthorized' errors in the console), we can verify that the proper auth settings are set in our resolves. This seems like an Amplify issue (see [Update(Mutation) returns Unauthorized even though IAM AuthPolicy is specified #9502](https://github.com/aws-amplify/amplify-cli/issues/9502)) but we just need to ensure that the Resolver provides something like this:

```
#if( $util.authType() == "IAM Authorization" )
  #if( !$isAuthorized )
    #if( $ctx.identity.userArn == $ctx.stash.unauthRole )
      #set( $isAuthorized = true )
    #end
  #end
#end
#end
#if( $util.authType() == "User Pool Authorization" )
  #set( $isAuthorized = true )
#end
```

In the respective `amplify/backend/api/<APINAME>/Resolves/<RESOLVERNAME>.auth.1.req.vtl`

Following the above steps, should provide authorization and authentication to both signed-in and general users, as well as any Lambda functions, throughout our apps.