## Sign In/Sign Up:

UserCleaner
- USER_POOL_ID environment variable
- mobile lambda - Cognito - AdminDeleteUser 
- mobile lambda - S3 - DeleteObject

signUpConfirmAndBuildBackendUser
- authuserGroupRole - S3 PutObject
- mobile-auth, mobile-authIdp - S3 PutObject

## VTL resolvers auth function
#end
#end <- delete

- updateQuestion - line 16 
- addTeamToGameSession - line 21
- updateTeamAnswer - line 21
- updateTeamMember
- updateTeam


## Google Sign In Attribute Mapping
Require mapping first_name and family_name so we can prepopulate those fields when user signs up w/ 
federated identity.

Attribute mapping:
- given_name -> given_name
- family_name -> family_name