In this document, you will see how to use [ohzi-boilerplate](https://github.com/ohzinteractive/ohzi-boilerplate) as an add-on for a Shopify e-commerce, but it should be similar to any other e-commerce.

There are 2 ways to use the boilerplate as an add-on:
- Using an HTML iFrame element.
- Putting the built code on the e-commerce by hand.

I will describe both methods and advantages and disadvantages of each one:

## Using an HTML iFrame element
This is the easiest and more secure way in terms of making sure that the boilerplate will run in the same conditions as its standalone version.

Here are some advantages and disadvantages:
### Advantages:
- Easy to integrate (you will see how to do it below).
- The boilerplate runs in an insolated scenario. That means that any modification on the main e-commerce code won't affect the boilerplate.
- The built code is the one you will use without any modification.

### Disadvantages:
- The load time can be higher.
- You need external hosting to host the boilerplate (or find a way to store the boilerplate code in the e-commerce and have the ability to access it with a public URL).
- The communication between the main site and the iFrame is limited and can be tedious.

### How to use this method
1. Build the boilerplate using `yarn build` command.
2. Grab all content in `dist` folder and put it in a web hosting or somewhere in the e-commerce that can be accessed with a public URL.
3. Create an iFrame element on the e-commerce page you want to put the boilerplate and put the public URL into the `src` attribute.
4. That's it. Then if you want to communicate with the boilerplate as an iFrame, you have to use [Post Messages](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage).

## Putting the built code on the e-commerce by hand
This method requires more steps, but it has interesting advantages like better integration with the main site and easier communication with the boilerplate API.

Here are some advantages and disadvantages:
### Advantages:
- You define a couple of `div` elements on the page you want the boilerplate, and you treat them like any other element in your site.
- You have control over the HMTL and CSS that the boilerplate will use.
- the `javascript` code of the boilerplate runs in the same context as the `javascript` code of the main site, so the communication between them is much easier.

### Disadvantages:
- The integration has extra steps.
- The HTML, CSS, or Javascript code of the main site can affect the boilerplate, and vice-versa.

### How to use this method
1. Build the boilerplate using `yarn build` command.
2. Grab the javascript content in `dist` folder and put it on the e-commerce as an asset.
3. Open the built HTML and extract the necessary code that the boilerplate need to run
4. Put this code into the page you want to show the boilerplate.
5. Do steps 3 and 4 for the CSS code.
6. Load the boilerplate javascript code on the desired page.
7. Make sure that the new HTML, CSS, and JS code don't affect any part of the e-commerce, and at the same time, the e-commerce code doesn't affect the boilerplate.

There's no prevalent method to use. Both work fine and we choose one or the other depending on the project. For instance, if we are integrating the boilerplate in complex e-commerce with bad smell code, we use an iFrame to make sure that our app will run fine. On the other hand, if we need to have control over the app performance and we have a lot of communication between the e-commerce and our app, we integrate our app by hand.

We have to study the main app first in order to choose the best method for that site.
