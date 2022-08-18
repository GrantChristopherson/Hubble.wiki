
## Feature List

1. Posts
> * GET Posts
> * CREATE new Posts
> * UPDATE one of your previously created Posts
> * DELETE a Post you had created 


2. Notes
> * GET all Notes by Post Id
> * GET all Notes by User Id
> * CREATE a new Note
> * UPDATE an existing Note of yours
> * DELETE a Note you've created


3. Follows
> * GET all Followings of current User
> * GET all Followers of yours
> * Add Following (CREATE, Follow)
> * DELETE Following (Unfollow)


4. Likes
> * GET all Liked Posts by current User
> * Add Like (CREATE)
> * DELETE Like


***



## Backend Routes

> Posts
> > * GET    /api/posts/:ownerId
> > * POST   /api/posts
> > * PUT    /api/posts/:id
> > * DELETE /api/posts/:id

> Notes
> > * GET    /api/posts/:id
> > * GET    /api/notes/:ownerId
> > * POST   /api/posts/
> > * PUT    /api/notes/:id
> > * DELETE /api/notes/:id

> Follows
> > * GET    /api/follows/:following_id
> > * GET    /api/follows/:follower_id
> > * POST   /api/follows/
> > * DELETE /api/follows/:id

> Likes
> > * GET    /api/likes/:userId
> > * POST   /api/likes
> > * DELETE /api/likes/:id


***



## Frontend Routes