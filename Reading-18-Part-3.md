# What are Namespaces?

Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths. This is particularly helpful when minimizing the number of TCP connections and other concerns within your app by introducing separation between communication channels.

There is a default namespace— '/'.

Each namespace emits a connection event that receives each Socket instance as a parameter

You can also set up custom namespaces by calling the of function on the server side, and on the client side you tell Socket.IO client to connect to that custom namespace.