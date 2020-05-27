In order to make changes to the MyMICDS SDK, which is used as a wrapper for the MyMICDS API, you need to first clone the repository on your system.

You can make your changes to the SDK, however, you won't be able to test them until you do the following: 

Go to the SDK repository and run `npm link`

Go to the `MyMICDS-v2-Angular` Repository and run `npm link @mymicds/sdk`

This should use your local version of the SDK in place of the one in github.

**DO NOT** hardcode the local path in `package.json`

Once you have made changes to the SDK, commit them normally, and contact an admin to publish them to npm. 