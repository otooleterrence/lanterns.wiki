### 9 March
- writing this after I got the third commit up, getting the webpack to run correctly

I had up and running a div for the app with a three example scene running successfully. I tried to change the dimensions of the div from the size of the window to the size of the div but got bizarre deformations. Tried to get the width and height of the div but it's not simple to get it from the backend, the sizes aren't stored on the element objects of the DOM, so unless you calculate dimensions and feed them into both it's very difficult to figure out the dimensions in real time.

I want the different components of the app to appear and replace each other in specific ways and I need more experience with react since it's still a bit over my head.

the most complicated part of getting started with react is making webpack work properly. Since all front end files need to be bundled into one for the client, we need webpack set up properly to even begin plugging react components together.