### left_frame.php (left-frame to display navigation buttons)
1.    logout: login, register
1.    login: username,create community,communities, logout, add post

### index.php
1.    include featured.php

### show_featured_community.php
1.    featured communities (bring one random public community, print description etc)

### list_communities.php
1.    login control
1.    list of communities, links to each individual community page (note if private)
   
### show_user.php?user_id=123
1.    login control
1.    if id is not given, show logged user's profile 
1.    show user's information
1.    show communities user belong to
1.    show posts
1.    show total post count, comment count, number of post upvotes received, number of comment upvotes received

### create_community.php
1.    login control
1.    form to create a community

### show_community.php?comm_id=123123
1.    login control
1.    if private community, join control
1.    public > join button
1.    private > request to join button
1.    details of a given community (shortdescription, createdon)
1.    posts in community (title, text, upvote button, links to each post.php)
1.       sort posts: reverse chronological order
1.       sort posts: use an algorithm similar to 9gag (later)

### show_post.php?post_id=123
1.    login control
1.    join control
1.    upvote button for post
1.    comments for given post
1.    upvote buttons for comments
1.    input for new comment

### create_post.php
1.    login control

### join_requests.php?comm_id=123
1.    login control
1.    admin control
1.    list outstanding requests > approve / reject