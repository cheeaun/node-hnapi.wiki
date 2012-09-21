**Note**: All responses are cached for 10 minutes.

GET /news
=========

Returns the 30 stories/posts from the front page.

Example request: [http://node-hnapi.herokuapp.com/news](http://node-hnapi.herokuapp.com/news)

GET /news2
==========

Returns the next 30 stories/posts from the front page.

Example request: [http://node-hnapi.herokuapp.com/news2](http://node-hnapi.herokuapp.com/news2)

GET /item/:id
=============

Returns the details of the story/post/item with (nested) comments.

Example request: [http://node-hnapi.herokuapp.com/item/3338485](http://node-hnapi.herokuapp.com/item/3338485)

GET /user/:id
=============

Returns details (account creation date, karma, etc.) of user.

Example request: [http://node-hnapi.herokuapp.com/user/julien_c](http://node-hnapi.herokuapp.com/user/julien_c)