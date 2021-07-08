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

The main difference between building the boilerplate as a standalone website, and use it as an add-on for an existing website, is that (depending on the method you choose), you won't be able to use the resulting HTML and CSS as a whole, but you have to manually grab the relevant HTML and CSS code and put it by hand on a specific place on your e-commerce.

