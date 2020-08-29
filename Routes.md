# Routes

GET "/" react build

GET "/api" testing route renders a little welcome

### Tweets

GET "/api/tweets/following/:userId" returns data for all tweets of followed users

GET "/api/tweets/:userId" returns data for all userId's tweets

GET "/api/tweets/:tweetId" returns a specific tweet

POST "/api/tweets/comment/:tweetId" route to post a comment

POST "/api/tweets/like/:tweetId" route to post like

### Users

POST "/api/user/login" user login form

POST "/api/user/signup" signup for new users

GET "/api/:user/" returns user data

GET "/api/user/following

GET "/api/user/follows