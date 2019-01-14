# Securing passwords
http://dustwell.com/how-to-handle-passwords-bcrypt.html
* don't store plain text passwords in database
* bad solution #2: store a 'one-way hash' of the password
  - theory - it should be impossible to undo a one-way hash
  - hackers can get access b/c most passwords are dictionary words that they can guess
- Summary: storing a simple hash (with no salt) is not secure -- if a hacker gains access to your database, they'll be able to figure out the majority of the passwords of the users.

* bad solution #3: sha1( fixed_salt + password
- salt the password before hashing it
- if hackers are in your database, they have access to your source code and know your salt

* bad solution #4: sha1(per_user_salt + password)
- create a new column in the db and store a different salt for each user
- hackers can't attack all users at the same time

* GOOD solution: bcrypt(password)
- hash function that is designed for passwords - takes longer to authenticate

# Basic Auth
https://en.wikipedia.org/wiki/Basic_access_authentication

# Intro to jwt
https://jwt.io/introduction/
* JSON Web Tokens
* open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object
* JWTs can be signed using a secret or a public/private key pair
## structure:
* header
* payload
* Signature
- xxxxx.yyyy.zzzz

## header
* two parts: the type of token and the signing algorithm
```{
  "alg": "HS256",
  "typ": "JWT"
}```

## payload
* contains the claims:
- registered, public, and private
- registered: predefined claims which are not mandatory to provide a set of useful interoperable claims
-- iss, exp, sub, aud

- public: can be defined at will by those using JWTs
- private: custom claims created to share info
```{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}```

## signature
* must have the encoded header, encoded payload, a secret, the algorithm specified in the head, and sign that

```HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)```

## summary: 
* The output is three Base64-URL strings separated by dots that can be easily passed in HTML and HTTP environments, while being more compact when compared to XML-based standards such as SAML.

# OWASP auth cheatsheet
https://www.owasp.org/index.php/Authentication_Cheat_Sheet