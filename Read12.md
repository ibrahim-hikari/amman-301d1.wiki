# EJS Partials

- The EJS partials help to unrepentant the needed information inside each file, like navbar, website header, and the footer of the website.
- it is important in partial to use dash `<%- %>` instead of `<%= %>` because you don't want to escape the HTML character.

- **The way to include the partials** in your file by using <%- include('partials/') %> like this:
```
<!DOCTYPE html>
<head>
    <title>Document</title>
</head>
<body>
    <%- include('partials/') %>
</body>
</html>
```
# [See Read 12 on wiki ](asd)