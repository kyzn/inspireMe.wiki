### left_frame.php (left-frame to display navigation buttons)
   logout: login, register
   login: username,create community,communities, logout, add post

### index.php
   include featured.php

### show_featured_community.php
   featured communities (bring one random public community, print description etc)

### list_communities.php
   login control
   list of communities, links to each individual community page (note if private)
   
### show_user.php?user_id=123
   login control
   if id is not given, show logged user's profile 
   show user's information
   show communities user belong to
   show posts
   show total post count, comment count, number of post upvotes received, number of comment upvotes received

### create_community.php
   login control
   form to create a community

### show_community.php?comm_id=123123
   login control
   if private community, join control
   public > join button
   private > request to join button
   details of a given community (shortdescription, createdon)
   posts in community (title, text, upvote button, links to each post.php)
      sort: reverse chronological order
      sort: use an algorithm similar to 9gag (later)

### show_post.php?post_id=123
   login control
   join control
   upvote button for post
   comments for given post
   upvote buttons for comments
   input for new comment

### create_post.php

### join_requests.php?comm_id=123
   login control
   admin control
   list outstanding requests > approve / reject