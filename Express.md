# Express Routing
Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, and so on).

Each route can have one or more handler functions, which are executed when the route is matched.

# Express Middleware
A piece of middleware is a function that hooks into the routing process, performing an arbitrary operation at some point in the chain (depending on what we want it to do), t’s commonly used to edit the request or response objects, or terminate the request before it reaches the route handler code.




# CRUD Operations with REST and Express
CREATE
app.post('/resource')
READ
app.get('/resource')
UPDATE
app.put('/resource/:id')
DESTROY
app.get('/resource/:id')


