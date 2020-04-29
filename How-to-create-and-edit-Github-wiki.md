This page is a tutorial page for Github wiki. This tutorial is based on []

In this page, we will talk about how to create a Github page and how to edit it. Below are quick links for different part of this tutorial:
* <a href="#create">How to create, edit, and add new Github wiki page</a>
* <a href="#topics">How to add topics/sections title</a>
* <a href="#links">How to create internal and external links</a>
* <a href="#tables">How to add tables</a>
* <a href="#images">How to add images</a>
* <a href="#anchor">How to add anchor links</a>



<a id="create" />

## How to create, edit, and add new Github wiki page

First, create a new Github project, then go the the project page in your browser, then you can see:

[[images/create_wiki.png]]

In above page, click the "wiki" button in the menu bar, then click the "Create the first page" button. After that, you'll see the edit page in your browser:

[[images/edit_page.png]]

In the edit page, you can type any content you want in the edit text block (the largest one). The top text block is for editing the page's title/topic. Please note that the wiki page here use **markdown** language mainly. 

After we finish editing, we can press the **preview** button to inspect the wiki page. Make sure you have preview the editing and the page is showing what you want before saving the page.

The "edit message" in above edit page is the message you want to add for this edit. It is like the message when you commit codes to Github. Although it is optional, we highly suggest you to add what you have done in this edit in the message. Because it can help the group works.

After you have done all of above step, you can save the page. The "Save page button" is under the edit message block.
After you save the page, you will see:

[[images/edit_and_new_page.png]]

This is the home/main page of your wiki. In this page, you can press "Edit" button to edit the home page. Or you can press "New page" button to create a new wiki page. The editing for new page is like the home page.



<a id="topics" />

## How to add topics/sections

After we have our wiki pages, now we can add some topics or sections title to our wiki.

In markdown, the title normally called "heading". There are six inbuilt size for the heading, from H1 to H6, and the H1 is the largest while the H6 is the smallest. 

The character "#" is setting the heading for page. The number of "#" control the size of heading, e.g, "#" for H1 and "######" for H6. After we use "#", the text behind it will be the heading.

For example, the codes for different size heading are below:

```html
# H1
## H2
### H3
#### H4
##### H5
###### H6
```
And the corresponding effects for above codes in wiki pages are:
# H1
## H2
### H3
#### H4
##### H5
###### H6

Then, you can change the text behind the "#" to your topic title for topics/sections title.



<a id="links" />

## How to create internal and external links

When we constructing our wiki, we may want to add some links in to the page. For now, we would like to introduce you two kinds of the link:
* Internal links: Links will go to the pages in your wiki/website
* External links: Links will go to other website (e.g. Baidu, wikipedia)

For internal link, we can use the relative path to redirect:
```html
[Text or description for the link](relative path for the internal link)
```

For example, in this sample wiki, we have two more wiki pages which are "Home.md" and "The-Australian-National-University.md". Then, the code for redirecting to these pages is:
```html
* [Text Home link](Home)
* [Text ANU link](The-Australian-National-University)
```

And it will show us:
* [Text Home link](Home)
* [Text ANU link](The-Australian-National-University)

For external links, the grammar is same as the internal link, but we should use the absolute url address as the link.
For example, the code:
```html
* [Concept of programming framework in "zhihu"](https://www.zhihu.com/question/325988088)
```

will show:
* [Concept of programming framework in "zhihu"](https://www.zhihu.com/question/325988088)

By using the links, we can make the visitor redirect to other pages easily.



<a id='tables' />

## How to add tables