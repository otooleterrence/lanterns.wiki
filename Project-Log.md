# 9 March
- starting this after I got the third commit up, running the webpack correctly

I had up and running a div for the app with a three [example scene](http://jsfiddle.net/hfj7gm6t/) rendering successfully. I tried to change the dimensions of the div from the size of the window to the size of the div but got bizarre deformations. Tried to get the width and height of the div but it's not simple to get it from the code, the sizes aren't stored on the element objects of the DOM, so unless you calculate dimensions and feed them into both the CSS and the renderer it's very difficult to figure out the dimensions in real time.

Overall, I don't think this project really needs react, it's very small overall. But I want the different components of the app to appear and replace each other in specific ways, the need to be modularized in a certain sense, but This could probably be mocked up using pretty vanilla html and css. However, part of what I'm trying to get better at here is react and I could use more practice with it.

I really don't need redux, there are not a lot of moving pieces, theoretically. I'll need to be using state and i'll need to figure out how to get things from the server in the version I want.

The most complicated part of getting started with react is making webpack work properly. Since all front end files need to be bundled into one for the client, we need webpack set up properly to even begin plugging react components together. I got a bunch of errors and needed to keep installing a bunch of node modules to get it to compile correctly.

1. The webpack needs to be installed and configured
2. Config file say the input and output files at the most basic
3. It won't know how to work with JSX in React components
4. Must install a bunch of babel to get it to load correctly
 - I installed ```npm install --save babel babel-core babel-preset-es2015 babel-preset-react babel-loader babel-preset-stage-2```
 -  I'm not sure what they all do, but I should research
 - [see this site](https://www.twilio.com/blog/2015/08/setting-up-react-for-es6-with-webpack-and-babel-2.html)

Next I need to decide If I want to use three-react or vanilla three.js. I fear that react-three won't allow me to do as much as vanilla three, but It could be better for injecting into my site.

# 10 March
**Stuff for today**
- I don't know why my favicon is still the favicon from the auther project. I want to change it though but it's not changing correctly with my stack over flow stuff.
- decide on three v. [three-react](https://github.com/Izzimach/react-three)
  - can I get three to do what I want it to do? do I need to use three react with my webpack setup? it is unclear right now
- figure out the generalized jpg maker
- get a scene running, get FPC and controls running
- work on splash screen interface/component
- what is my visual styling like?
  - fonts and colors
- jpg maker, think Paper or something.
 - just did some cursory digging and it seems that I'll be able to use Paper.js, it seems to generally use vectors, and has a rasterize() function to send back a 72 dpi image, which is exactly what I need.
 - the difficult part will be learning and setting it up.

## Working Notes: 
- react can be injected directly into the body, no need for a container div if you don't want one.
- you can do simple source maps for webpack by inserting the line ```devtool: 'source-map',``` into the config file. it's slower but this is a very small app size isn't a huge issue.
- three is not modular in an es6/bundle-friendly way. So I think I'll need to load three.min as a global object in the html and then use it in my own 
- I'm going to use vanilla Three for now. i don't feel like implementing react framework for this.
- I should look up how to use script tags inside of react, to include the three files only when on a certain component.

# 13 March
Last night I was up until 2 trying to finish this project. got pretty far and made it to a presentable place. However there is still a bunch more stuff that I want to do with it. I spent a bunch of time trying to get the composers up so that I can have a bloom pass and a film grain pass. I was able to get the render pass to work with the composer but I was unable to get the other two passes to work. I really want to keep trying though 