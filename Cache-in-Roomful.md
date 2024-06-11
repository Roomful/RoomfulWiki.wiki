Roomful contains several collections (caches) for different purposes. This article will keep track of those caches as well as a description of purpose, implementation, and API when applicable. 

## Users Cache
User cache is implemented under the `IUsersService` service.  The cache contains `IUserTemplateSimple` objects stored in the map using **user id** as the key. 

**Purpose:**
* Minimize the amount of requests sent to the server side.

**When Items are added:**
* When user info is requested via service API, it will be stored in the service cache. External users can also add to users' cache using `IUsersServiceInternal.CacheUser(UserTemplateSimple userTemplate)` method.

**When cache is cleared:**
* The cache is only removed during the **Logout** or **Network Switch**.