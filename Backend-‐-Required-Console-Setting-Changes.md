## Sign In/Sign Up:

UserCleaner
- Env Variables: USER_POOL_ID
- mobile lambda - Cognito - AdminDeleteUser 
- mobile lambda - S3 - DeleteObject

signUpConfirmAndBuildBackendUser
- authuserGroupRole - S3 PutObject
- mobile-auth, mobile-authIdp - S3 PutObject

PreSignUp
- Env Variables: API_MOBILE_GRAPHQLAPIENDPOINTOUTPUT, API_MOBILE_GRAPHQLAPIIDOUTPUT
- Permissions: Allow: appsync:GraphQL

## VTL resolvers auth function
#end
#end <- delete

- updateQuestion - line 16 
- addTeamToGameSession - line 21
- updateTeamAnswer - line 21
- updateTeamMember
- updateTeam
- createTeam

## App Client Attribute Permissions
- Ensure read/write granted for all attributes
- Ensure above permissions applied to both web clients


## Google Sign In Attribute Mapping
Require mapping first_name and family_name so we can prepopulate those fields when user signs up w/ 
federated identity.

Attribute mapping:
- given_name -> given_name
- family_name -> family_name

## Amplify Auth Settings:

- networking: amplify update auth

Using service: Cognito, provided by: awscloudformation
 * What do you want to do? Walkthrough all the auth configurations
*  Select the authentication/authorization services that you want to use: User Sign-Up, Sign-In, connected with AWS IAM controls (Enables per-user Stor
* age features for images or other content, Analytics, and more)
*  Allow unauthenticated logins? (Provides scoped down permissions that you can control via AWS IAM) Yes
*  Do you want to enable 3rd party authentication providers in your identity pool? No
*  Do you want to add User Pool Groups? No
*  Do you want to add an admin queries API? No
*  Multifactor authentication (MFA) user login options: OFF
*  Email based user registration/forgot password: Enabled (Requires per-user email entry at registration)
*  Specify an email verification subject: Your verification code
*  Specify an email verification message: Your verification code is {####}
*  Do you want to override the default password policy for this User Pool? No
*  Specify the app's refresh token expiration period (in days): 1
*  Do you want to specify the user attributes this app can read and write? Yes
*  Specify read attributes: Email, Family Name, Given Name
*  Specify write attributes: Family Name, Given Name
*  Do you want to enable any of the following capabilities? Add User to Group
*  Do you want to use an OAuth flow? Yes
*  What domain name prefix do you want to use? <DOMAIN NAME PREFIX>
*  Which redirect signin URIs do you want to edit? 
*  Do you want to add redirect signin URIs? No
*  Which redirect signout URIs do you want to edit? 
*  Do you want to add redirect signout URIs? No
*  Select the OAuth flows enabled for this project. Authorization code grant
*  Select the OAuth scopes enabled for this project. Email, OpenID, Profile, aws.cognito.signin.user.admin
*  Select the identity providers you want to configure for your user pool: Google
*  Enter your Google Web Client ID for your OAuth flow: <GOOGLE CLIENT ID>
*  Enter your Google Web Client Secret for your OAuth flow:  <GOOGLE CLIENT SECRET>
*  Do you want to configure Lambda Triggers for Cognito? Yes
*  Which triggers do you want to enable for Cognito? Post Confirmation, Pre-signup
*  What functionality do you want to use for Post Confirmation? Add User To Group
* What functionality do you want to use for Pre Sign-up? Create your own module


## Cognito Verification Code Email Settings:

subject: `Your RightOn! code`

body:
```
<p> Your verification code is: </p>
<h1> {####} </h1>
<p>  We look forward to supporting you in the journey to transform mistakes and wrong answers into learning opportunities!  </p>
<p> - Team RightOn! </p>
```
