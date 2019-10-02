# What are JSON Web Tokens?

JSON Web Token is an internet standard that "defines a compact and self-contained way for securely transmitting information between parties as a JSON object". ([source](https://jwt.io/introduction/))

We use JSON Web Tokens when dealing with authorization or when exchanging information. Using JWTs, users can access routes, services or resources that are permitted with that token. You can also make sure users are who they say they are, using public and private key pairs. 

**The Structure of a JSON Web Token includes:** 
* Header
— Consists of two parts: the type of the token (JWT) and the signing algorithm being used. 
* Payload
— This contains the claims, which are generally statements about the user and any additional data.
* Signature
— The signature takes the encoded header, the encoded payload, a secret, the algorithm that is specified in the header, and then creates the signature.