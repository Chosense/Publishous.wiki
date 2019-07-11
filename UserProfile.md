User Profile Class
==================

A UserProfile vertex represents a user that is accessing the content stored in Publishous. A user profile can represent both identified and anonymous users.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) -> [EntityBase](EntityBase) -> UserProfile


Common Properties
-----------------
A UserProfile uses the following common properties.

- `Key:string` - The subject, i.e. an identifier that identifies the user. For authenticated users this is the same as the `sub` claim in the [ID token](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) sent to the [Publishous API](API).
- `Title:string` - The display name for the user profile. Usually the user's full name.


Additional Properties
---------------------
The UserProfile defines also the following additional properties.

- `Email:string`: The e-mail address of the user that the user profile represents.


Personally Identifiable Information
-----------------------------------
Much of the data stored in UserProfile vertices are classified as Personally Identifiable Information, or [Personal data](https://en.wikipedia.org/wiki/Personal_data). You have to handle this information according to the rules and regulations effective in the regions of your users.