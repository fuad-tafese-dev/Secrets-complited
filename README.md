# Secrets App

This is an authentication project I built while learning back-end development. The idea is simple: users register or log in, and then they can share a secret anonymously on a page where everyone can see the secrets but not who wrote them.

I used Express and EJS for the pages, MongoDB with Mongoose for storing users, and Passport for authentication. Users can register with email and password, or log in with Google. Passwords are hashed with bcrypt, so they are not stored as plain text. Once you are logged in, you can submit your secret and it shows on the secrets page.

This project taught me a lot about sessions, cookies and why you should never store passwords directly. The Google login part was confusing at first, especially the callback route.

## How to run it

You need Node.js and MongoDB. Create a `.env` file with `CLIENT_ID`, `CLIENT_SECRET` (from Google) and `SECRET` (for the session), then:

```
npm install
node app.js
```

Then open http://localhost:3000. Please don't commit your real .env file.

Fuad Tafese — github.com/fuad-tafese-dev
