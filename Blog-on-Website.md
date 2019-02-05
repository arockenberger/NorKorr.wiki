We have a working website with blogging functionality!

# How to… Write Blog Posts for the NorKorr Website

## Create a post
In order to write blog posts, you create a file in the folder [_posts](https://github.com/arockenberger/NorKorr/tree/master/_posts).

The file has to have a name following this pattern:
YYYY-MM-DD-title.markdown

## Use Markdown
It is written in markdown

Here's a [cheat sheet](http://nestacms.com/docs/creating-content/markdown-cheat-sheet)
## Use a Header
It has to have a "header" that looks like this:

` ---`<br/>
` layout: post`<br/>
` title:  "A Catchy Title For The Blogpost"`<br/>
` date:   YYYY-MM-DD`<br/>
` author: Firstname Familyname`<br/>
` categories: General`<br/>
`---`
## Categories
At the moment, there is only one category, "General". If you want to add another category, you need to add it to the _config.yml file. Open the file and scroll to line 58, where it says:

` # Category descriptions (for archive pages)`<br/>
` descriptions:`<br/>
`   - cat: jekyll`<br/>
`     desc: "Posts describing Jekyll setup techniques."`<br/>
``<br/>
`   - cat: general`<br/>
`    desc: "Posts of general nature"`<br/>

and add another category following the pattern. Keep descriptions short and precise.

As a rule of thumb, 5–7 categories are good, 10 are probably too much.

## Tags

## How Long Should a Blogpost Be?
As a rule of thumb (again), a blog post should have something between 300–500 words. It can be much shorter or much longer, though! I would say that 1.000 words is too long and will probably not be read completely, thus splitting a really long post into two or more could be smart. A very short blog post, e.g. for news or sharing a link with a short description, is fine.

## Language
It is recommended using English for blogging when the audience is mainly "international". In the case of NorKorr, using Norwegian could be a smart choice, too. Use the language tag "Norwegian" or "English" for your blog posts!

## Frequency
A blog is a serial genre. Generally, a frequency of once a week up to once a month is considered optimal, with more frequent posts being preferred. Experience shows that frequency depends very often on time and motivation, so setting too high goals should be avoided. A once-every-other-week frequency seems reasonable for a project like NorKorr.

## Audience
See a blog as a two-fold communication genre: It addresses a rather anonymous – and often changing – audience which might be interested in the project or small parts of it. But it also addresses the project team members and other collaborators and serves as a platform for informing about what's going on. There should be no private or personal information in a blog post, but it can be quite informal and colloquial. Anything from "We published a new collection of letters" to "I read an interesting article" to "Look at this cool project I found online" is possible – and much appreciated.