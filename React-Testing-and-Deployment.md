## Read
* [static rendering - enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)
* [shallow mounting - enzyme](https://airbnb.io/enzyme/docs/api/render.html)
* [full mounting - enzyme](https://airbnb.io/enzyme/docs/api/mount.html)
* [snapshot testing](https://jestjs.io/docs/en/snapshot-testing)
* [deploying react apps to aws cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
* [ci in react/aws](https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)

## Shallow Rendering API
Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.

## Static Rendering API
Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.
render returns a wrapper very similar to the other renderers in enzyme, mount and shallow; however, render uses a third party HTML parsing and traversal library Cheerio. We believe that Cheerio handles parsing and traversing HTML extremely well, and duplicating this functionality ourselves would be a disservice.

For the purposes of this documentation, we will refer to Cheerio's constructor as CheerioWrapper, which is to say that it is analogous to our ReactWrapper and ShallowWrapper constructors. You can reference the Cheerio API docs for methods available on a CheerioWrapper instance

## Snapshot Testing
Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.

A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match: either the change is unexpected, or the reference snapshot needs to be updated to the new version of the UI component.

## Skim
* [selenium](https://www.seleniumhq.org/)
* [web driver](http://webdriver.io/)
* [nightmare](http://www.nightmarejs.org/)

## Watch

## Bookmark
* [styleguidist](https://react-styleguidist.js.org/docs/getting-started.html)
* [enzyme](https://airbnb.io/enzyme/docs/api/)
* [nightmare](http://www.nightmarejs.org/)
* [AWS](http://aws.amazon.com)
