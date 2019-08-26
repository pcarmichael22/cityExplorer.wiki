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

