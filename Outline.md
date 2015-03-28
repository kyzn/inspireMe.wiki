### header.php, footer.php, index.php
1.    **guests**: login, register buttons and a featured community
1.    **users**: username (link to profile), create community, communities, logout, add post buttons and a featured community.

### show_featured_community.php
1.    featured communities (bring one random public community, print description etc)

### list_communities.php
1.    available only for users (guests will be redirected into index)
1.    list of communities, links to each individual community page (private communities will have a special mark)
   
### show_user.php?user_id=123
1.    available only for users (guests will be redirected into index)
1.    if id is not given, show logged user's profile (ie. redirect to show_user.php?user_id=$_SESSION['UserID'] 
1.    show user's information
1.    show communities user belong to
1.    show posts
1.    show total post count, comment count, number of post upvotes received, number of comment upvotes received **(gamification)**

### create_community.php
1.    available only for users (guests will be redirected into index)
1.    form to create a community

### show_community.php?comm_id=123123
1.    available only for users (guests will be redirected into index)
1.    if it's a private community, we'll check whether user is already in the community. if not, posts will be hidden.
1.    public > join button (unless already joined)
1.    private > request to join button (unless already joined OR sent a join request)
1.    details of a given community (shortdescription, createdon)
1.    posts in community (title, text, upvote button, links to each show_post.php)
1.       sort posts: reverse chronological order
1.       sort posts: use an algorithm similar to 9gag (later)

### show_post.php?post_id=123
1.    available only for users (guests will be redirected into index)
1.    if community is public, post will be visible to all. if private, we need to perform a check to see whether logged in user is a member of given community. if not, post will be hidden (redirect to show_community.php?comm_id=123 with error message)
1.    upvote button for post
1.    comments for given post
1.    upvote buttons for comments
1.    input for new comment

### create_post.php
1.    available only for users (guests will be redirected into index)
1.    if user is in zero communities, redirect to index with an error message.
1.    there will be dropdown for communities, populated by names of communities user is a member of.

### join_requests.php?comm_id=123
1.    available only for users (guests will be redirected into index)
1.    available only for admins of given community (users will be redirected into show_community.php?comm_id=123)
1.    list outstanding requests > approve / reject