# Lesson 3: Asynchronous forms

```
fun handleForm(s,i) {
  replaceNode(<div id="result">
      <p>The string was: {stringToXml(s)}</p>
      <p>The integer was: {intToXml(i)}</p>
      </div>,
      getNodeById("result"))
}

fun mainPage () {
  page 
    <html>
    <body>
      <h1>Example form, take 2</h1>
      <form l:onsubmit="{handleForm(s,stringToInt(i))}">
        A string: <input l:name="s" value="foo"/>
        An integer: <input l:name="i" value="42"/>
        <button type="submit">Submit!</button>
      </form>
      <div id="result" />
      </body>
    </html>
}


serveThis(mainPage)
```