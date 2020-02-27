I wanted to build a blog for publishing articles and some python programmes, thus, I may have a hard time using wordpress, which sounds like the simplest, in conjunction with my python codes. Why not fork one of the python-blog repos?
After trying out alot of them, read more in the next section, none of them seems to solve my needs as stated below.

The needs that call for the development of the flask blog app, are listed below. Obviously, if this are not the features you needed, you may simply jump to the next section to see other available options built by some brilliant people, in fact there are alot out there you can pick from, so feel free to explore alot of other brilliant options out there depending on your needs.
### List of the requirements
1. Support Postings by Many Users.
2. Article should support tagging
3. Articles must be editable even after publishing
4. One must be able to put posts in draft untill published
5. Allow assigning of multiple rigths to the blog posters: In general, I need three rights.
    * Authour: Users will be able to write an article and edit only their articles
    * Editor: Anyone given this right will be able to create a new article, and edit all posts, even if it does not belong to them
    * Registrar: Will be able to add new users, assign rigths, and edit users details.  
    *Note: Users can be given multiple roles*
6. Posts should be written in markdown and I must be able to preview in real-time while editing. That is, I should be able open preview windows side-by-side with the markdown text-box.
7. Articles must be searchable.
8. Display related articles to the current article being read.
9. Extendable for use in existing applications: Thus should be cotained in a blueprint to make things easy to whoever wants to port it into another application
10. Must be able to host some light-weight files, which may be linked to from in the blog posts


## Why not fork one of the python-blog repos 
There are currently a gazillion number of already available python blog frameworks like, Flask-Blog, Flask-Blogging, Simple-Flask-Blog, and Weblog, which are all brilliant, but based on my needs, there is no single that ever address all my problems. For example, after trying out several of them, I short listed two, which were Flask-Bloogging and Weblog.  
* Flask-Blogging is highly sophisticated and provides alot of functionalities out of the box, but the down-sides, in my own applications will be: dirty url(which I have raised an Issue ticket for), and 2. currently, It does not support search functionalities (though this issue has been raised by the owner). At first, I believe Flask-Blogging is the only option I had but its complex structure makes tweeking a relatively long process task for a 'beginner' like me.  
* Weblog is very simple Flask blog application, it lacks a whole lot of features out of the box, but its simplicity makes it highly customizable, but the major drawback is that it only support posting opf articles by sending a post request to the publish end-point. Again, having to add a whole lot a functionalities makes one look as if one is build an entirely new programe.