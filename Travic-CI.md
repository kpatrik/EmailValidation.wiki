We added the procejt to Travis, for CI.

We were missing the **.travis.yml** file, so we added that in an upcoming commit with this content:

`language: csharp`   
`solution: EmailValidation.sln`

After that, we could see the result of the builds on [travis-ci.org](http://travis-ci.org)