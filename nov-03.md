How to make your site dynamic

Two main ways

1. Redirect to a different page when the user submits a form
2. Store data and render same page with different data

In order to have the user submit data you need a form with a POST

```
<form method="POST" action="/your_page">
    <textarea name="textInput" rows="10" cols="20"></textarea>
    <button>Submit</button>
</form>
```

You can then access this on the server in your view function with

```
text_input = request.POST['textInput']
```