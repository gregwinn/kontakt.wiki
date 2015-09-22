# Kontakt Gem
This Ruby Gem is intended for Kontakt API use only. This Gem is a wrapper based on the API documentation available. [http://docs.kontakt.io/rest-api/stable/resources/](http://docs.kontakt.io/rest-api/stable/resources/) 


## Resources
Each class is named after a Kontakt API resource, and is always preceded by the module name `Kontakt::CLASS.METHOD`.

* [Analytics](https://github.com/gregwinn/kontakt/wiki/Analytics)
* [Config](https://github.com/gregwinn/kontakt/wiki/Config)
* [Device](https://github.com/gregwinn/kontakt/wiki/Device)
* [Firmware](https://github.com/gregwinn/kontakt/wiki/Firmware)
* [Venue](https://github.com/gregwinn/kontakt/wiki/Venue)


## How to contribute to Kontakt
Use Kontakt beacons and what to help the cause? Contributing to Kontakt is not only wanted but it is needed to to make sure it meets the needs for your project. We encourage you to submit new ideas that help move the Gem forward but also follow our simple guidelines. Below is information on how to submit a pull request with newly added features.

1. Get started by forking the repository to your own personal account.
2. Pull the project down to your local environment and checkout the development branch. `git checkout development`
3. Make changes, that conform to our guidelines then commit them back to `development`. Please make sure your commit messages are clear and explain the changes made.
4. Now submit a pull request and explain the changes you are making and why.

Your pull request will be reviewed and confirmed that it meets our guidelines. Once complete your request will be merged into master pending the next version release of the Kontakt Gem.

### Guidelines
Kontakt Gem was created to be a simple wrapper around the Kontakt API. The Gem does not include any procedural code or blocks of code that modify the response from Kontakt. When contributing to the Kontakt Gem please keep the following in mind:

1. Will this be useful to others?
2. Your changes should not alter the response from Kontakt's API in any way.
3. Comments are not required but are very much welcome.
4. Your changes should not add any new dependencies.

Before considering a change, please ask any questions you may have so that we may help you complete your project goal.