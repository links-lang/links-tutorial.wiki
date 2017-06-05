
# Lesson 1: Hello, world

Let's start with the simplest possible program: one that just prints "Hello, world" (albeit on a Web page):

```
fun mainPage (_) {
  page 
    <html>
    <body>
    <h1>Hello world!</h1>
    </body>
    </html>
}

fun main () {
  addRoute("",mainPage);
  servePages()
}

main()
```

This is a tiny bit more complicated than you might expect.  Let's go through the main components of the program:

1. The `mainPage` function defines what to do to render the main page of the program.  The keyword `fun` starts a function definition, which can take an argument, but we don't actually need the argument so we just write `_` (wildcard) instead of giving it a name.  The body of the function is enclosed in curly braces.

2.  The body of the function defines the return value.  In Links, the body of a function is evaluated to a value, which is returned.  In this case, the return value is a *page*, defined using the `page` keyword.  Pages can be defined using XML literals; for example, here we write `<html>` and `<body>` tags, then `<h1>Hello world!</h1>`, then the appropriate closing tags.  The difference between a page and an XML value is that a page has additional structure needed for Links to render the page as the result of a web request (for example to handle any forms embedded in the page).  

3.  The `main` function, which takes no arguments, simply calls two functions `addRoute` and `servePages`.  The `addRoute` function takes a string, giving the route to the page, and a function that says what page to render when the route is visited.  In this case, we set the empty route to `mainPage`, so that the `mainPage` will be returned if the Links server's root URL is visited.

4. The `servePages()` function call starts the Links web server.  This function never returns; from now on the functions registered using addRoute will be called whenever the corresponding routes are visited.

5.  Finally, the call to `main` runs the `addRoute` and `servePages` functions.