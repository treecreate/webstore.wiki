Treecreate uses Spring Security to manage authentication of API requests.
We have decided to avoid using third party providers like Okta and Auth0 in order to decrease complexity and not compromise on needed features.

The authentication is based on an access token in a form of a JSON Web Token (JWT).
The API creates said token during the login flow, and the client can use it to authenticate future requests.

## Frontend

The frontend applications use local storage to save the access token along with other authentication-related data like basic user information.
While the local storage can be modified by the client, any confidential data is fetched from the API and undergoes authorization, thus eliminating the risk of bypassing the authentication system by modifying data on the client.

#### API requests

Each request to the API includes a `bearer` header which contains the access token. The header is set in the [AuthInterceptor](https://github.com/treecreate/webstore/blob/development/apps/webstore/src/app/shared/helpers/auth.interceptor.ts#L19).
The token is used to authorize the requests, and in case it fails the API will deny access to the given resource.

#### Limiting page access

The routing modules utilise the [AuthGuard](https://github.com/treecreate/webstore/blob/development/apps/webstore/src/app/shared/guards/auth/auth.guard.ts) to verify that the given user has the necessary role to access the given route.

#### AuthUser object

When user logs in via the API, a [AuthUser](https://github.com/treecreate/webstore/blob/development/libs/interfaces/src/lib/user/user.interface.ts#L1) object is returned. The object includes the access token, as well as some basic user information like the email and roles.

## API

> Stub
