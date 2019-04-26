If you ever want to add to the Wiki and aren't sure how to do something, check this page for information. If there is something you want to do that isn't here, check in with the "messenger" team and see if they know the answer. Don't be afraid to ask so we can update this page and make the Wiki easier to use for everyone.

***

# Creating a Page

No matter where you are in the Wiki, if you ever want to create a new page simply click on the "New Page" button on the top left. You should be redirected to a page like this:

![Imgur](https://i.imgur.com/JNdF7Yt.png)

The "Title" field: Exactly what it sounds like. Will also be the page's name when looking at a list of pages in this wiki. Try to make it as clear as possible what is being discussed so people can easily search up what they want from the wiki.

The Write tab is where you'll be doing the most writing. By default, it should be in the "Markdown" edit mode. This page will mostly be giving tips on working in "Markdown" mode, but if a reason comes up to switch, let the team know. 

The Preview tab lets you check out how the page will look. Frequently check this to see if the things you added to your page are working properly, especially image links.


***


# Headers

If you ever want to create headers, click on the "h1", "h2", or "h3" buttons at the top. Each one corresponds to a different header format. Here you can see the three different headers. If you want to type them manually into the markdown, the corresponding text is:

```
# h1
## h2
### h3
#### h4
##### h5
###### h6
```

# h1
## h2
### h3
#### h4
##### h5
###### h6

***

# Emphasis

If you want to add italics or bold to your text, you either click on the buttons at the top "B" and "i" then typing the words you want bolded/italicized. Or type in the following:

```
Italics: *asterisks* or _underscores_.

Bold: **asterisks** or __underscores__.

Italics and Bold: **_asterisks and underscores_**.

Strikethrough: ~~Scratch this.~~
```

The above looks like this:

Italics: *asterisks* or _underscores_.

Bold: **asterisks** or __underscores__.

Italics and Bold: **_asterisks and underscores_**.

Strikethrough: ~~Scratch this.~~

***

# Lists

If you want to write a numbered list, just use the numbers as you would normally. Or if you want bullet points, use "*", "-" or "+". For example:

```
1. Item one
2. Item two
3. Item three
* Bullet point one
+ Bullet point two
- Bullet point three
```
Which looks like:
1. Item one
2. Item two
3. Item three
* Bullet point one
+ Bullet point two
- Bullet point three


# Horizontal Lines

If you ever want to create horizontal lines, either click on the "HR" button at the top. You can see an example of the horizontal line between the sections on this page. To type it out manually in the markdown, type:

```
***
```

***

# Hyperlinks

If you ever want to link to a different page in the Wiki or even other pages on the internet, use the "Hyperlink" button that comes right after "h3" at the top. You can also manually type it out instead of filling the fields. Type it out as: 

```
[Link Text](URL)
```

Link Text: What text will actually show up on the page for people to click on.
URL: The actual link to the page you want to open on click.

[Example Link](https://github.com/team-Pluto/projectPluto/wiki)

# Image Links

If you ever want to add an image to your page, you will have to a bit of work. If it is an image that already exists on the web, then use the "Image" button at the top. It should be next to the "B" bold button and the "Hyperlink" button. You can also manually type it out instead of filling the fields. Type it out as: 

```
![Alt Text](Image URL)
```

Alt Text: Alternate text that will display if the image URL is broken.
Image URL: The link to the image you want to show.

It is recommended that if you want to put a new image that doesn't exist on the internet that you use Imgur. **If anybody has a better recommendation for an image hosting site, let the messenger team know.** Simply upload the image to your own account, and click on the top right, and navigate to "Get share links":

![Imgur](https://i.imgur.com/0gg2pbF.png)

From the pop-up from "Get share links", copy the markdown link provided in the bottom right under "Markdown(Reddit)":

![Imgur](https://i.imgur.com/9O8O3xg.png)

In the page you're writing, simply paste the link from Imgur where you want the image to show up, and add a "!" before it. An example would be: 
```
!\[Imgur](https://i.imgur.com/9O8O3xg.png)
```

***

# Tables

If you want to write tables in your markdown, you will have to write it manually.

Colons can be used to align columns.
```
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```
There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.
```
Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```

Table one:

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

Table two:

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
***

# Block quotes

If you need to write a block quote, which is useful for simulating replies, or just keeping a quote together, clock on the " " " button at the top next to the "HR" button, or just write:

```
> Example block quote, which will wrap around and make this look so much better. By the way you can add in **bold** and other markdown in the quote itself. 
```

Which looks like:
> Example block quote, which will wrap around and make this look so much better. By the way you can add in **bold** and other markdown in the quote itself. 

***

# Code Snippets/Blocks

If you want to show some code on your page (ew), then you will have to type the following:

````
 ```
 public bool isDead = true;
 ```
````

The above looks like:

```
public bool isDead = true;
```

If you want highlighting in your code, then you need to specify what language it is in:

````
```c#
public bool isDead = true;
```
````

Which looks like:

```c#
public bool isDead = true;
```