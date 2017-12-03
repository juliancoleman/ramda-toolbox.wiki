Welcome to the ramda-toolbox wiki!

All available functions and categories can be found in the side bar, under `Ramda Toolbox`. Please note that at this time, the wiki is under constant construction and not all signatures and examples have been written or finalized yet.

The validity of these functions are as so: __*I use a lot of these functions on the daily in my own projects*__. Although, I am tired of writing the same function 8 different times to do the exact same thing. I tried to remedy this by having one giant helper file, but that actually didn't make very much sense, especially since so many projects shared identical helper files. This is _that_ helper file, with some neat tricks added on. Some of these functions, I may never end up using, but my hope is that someone will find use out of this library, namely the `bitwise` functions.

As with Ramda, all functions with more than one argument take in their arguments backwards. This is for the purpose of currying, and _supplying arguments_. An example of this is like so:

```js
R.compose(
  R.map(R.filter(R.has("lastLogIn"))),
  RT.assocByKey("id")
)(myTestObj);
```

You can see that we've been able to leave off the final arguments of our functions, while we supply our input at the bottom of `compose`. This is a functional way of writing code, using a method called `currying`. Most RT methods are curried, so just be mindful of the set of parameters and how the function actually works. This library was written with currying in mind.