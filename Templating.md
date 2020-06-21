# Templating

<!-- Why and what is ejs -->
We chose to use EJS (Embedded JavaScript), it looks a lot like defealt html but with some extras where you can insert Javascript inside the document using `<% %>`or use dynamic data using `<%= %>`

## Rendering EJS templates
first of all we need to set EJS as our templating engine for Express 
```js
app.set('view engine', 'ejs');
app.set('views', 'views');
```

After having this setup we now can create our ejs templates and render them
```js
router.get('/chat', (req, res) => {
    res.render('./chat.ejs');
});
```

## Using EJS
Passing data into your EJS templates
```js
router.get('/chat', (req, res) => {
const messages = ['Hey','Hello','🦐'];

res.render('./chat.ejs', {data: messages});
});
```

Rendering dynamic values in EJS
```html
<h1><%= data.name %></h1>
```

For loops inside EJS
```html
<% for (let i = 0; i < data.messages.length; i++) { %>
    <div class="message messageSend">
        <p>
            <%= data.messages[i].content %>
        </p>
    </div>
<% } %>
```

Loading in components and passing through data can be done like this
```html
<section class="chatComponents">
  <%- include('components/chatSidebar.ejs', {data: users}) -%>
  <%- include('components/chatMessages.ejs', {data: chats}) -%>
  <%- include('components/chatSend.ejs') -%>
</section>
```