# How to Use JSON Web Tokens

When a user successfully signs in to your website using their credentials, they will receive a JSON Web Token. When accessing different pages in the website, the server's protected routes will check for a valid JWT in the Authorization Header. If it's in the Header, then the user can get access to that page, if not they will receive an error. 

Secret information should not be put in the JSON Web Tokens, as the information inside is exposed to all of the users. 