html forms demo

-// middleware - functions that run in the middle of your code

`app.use` - this tells express to use the function passed in the middle
`app.use(express.urlencoded({extended: true}));`
this line of code takes all the form data and stores it in the request.body

`App.use(express.static(‘./public’));`
This allows us to take inputs from the front end and send them to the server / database

express.static directs you to the public folder, by default if there is an index, it gives you the index. 

additionally it makes other files like images, cdd, frontend js if available

`app.post('/contact', (req, res) => {console.log('it worked')
res.sendFile('./thanks.html', {root: './public'})
});`

a post route sends input from forms, like a message within an envelope.
you can send a file as long as the file is in the public folder.

`app.get('*', (req, res) => response.status(404).send('This route does not exist')

EJS - Embedded JS Templating

Its a server side templating library
to install ->
`$ npm install ejs`
`let ejs = require('ejs'),
    people = ['geddy', 'neil', 'alex'],
    html = ejs.render('<%= people.join(", "); %>', {people: people});`

`app.set('view engine', 'ejs');`
this sets the default view engine used to render html to be ejs.

To put data into a template, you need a route that wants data
`app.get('/', (req, res) => {
response.render('')
});`

// when using EJS my file needs to live in a "views" folder
You can write vanilla html in a .ejs file. It allows your browser to render it like html

//syntax for making things appear in EJS is <%= this evaluates the js and prints to the page %>

the equal symbol means that it will print to the screen




