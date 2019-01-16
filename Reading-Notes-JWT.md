# Intro to JSON Web Tokens
https://jwt.io/introduction/

## What is a JSON Web Token
* open standard that defines a way to securly transmit information between parties as a JSON object
* trusted by signing it with a secret key or a public/private key

## When you should use JWT
* authorization
* information exchange

# Are JWTs secure
https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure

## digital signatures:
* HMAC - Hash(content + secret)
* digital signatures must match in order to be able to send and receive content