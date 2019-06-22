<img align="right" src="https://raw.githubusercontent.com/joblo2213/Minzomat/master/images/minzomat.png" height="128" width="128">  

# Writing embeds  
To write a custom embed just send a new message in a channel where you have the permission to manage messages.  

You tell the bot that your message contains instructions for an embed by starting the first line with `$embed:`.  
In the following lines you may now define the instruction/content of that embed.

### Keywords

 For changing settings like the embed author, the color and similar you assign values to the following keywords:

* `$autor:`/`$a:` - the name of the author that should be displayed in the embed

* `$authorUrl:`/`$author-url:`/`$au:` - The url you are forwarded to when clicking on the author  
_(will be ignored if no author no author name is specified)_

* `$authorIcon:`/ `$author-icon:`/`$ai:` - The avatar of the author  
_(will be ignored if no author no author name is specified)_

* `$titleURL:`/`$title-url:`/`$url` - The hyperlink you are forwarded to when clicking on the title  
_(will be ignored if no author no title is specified)_

* `$thumbnail:`/`$thumbnailImage:`/`$thumbnail-image:`/`$ti:` - The thumbnail image that is displayed in the upper right corner of the embed.

* `$image:`/`$i:` - The large image that is displayed inside the embed

* `$video:`/`$video:` - The video that is displayed inside the embed

* `$timestamp:`/`$t:` - The time that should be displayed in the footer of the embed in the [ISO_8601](https://wikipedia.org/wiki/ISO_8601) format (_example: `2019-06-15T12:26:01+02:00`_. `now` will display the time when the embed was created

* `$footer:`/`$f:` - The text displayed in the footer of the embed

* `$footerImage:`/`$footer-image:`/`$fi:` - The small icon displayed near the footer text  
_(will be ignored if no footer text is specified)_

* `$color:` / `$c:` - Color of the stripe on the side of the embed. Allowed formats are hex (`#1884B2`), rgb (`rgb(24,132,178)`), hsb (`hsb(197.92,0.8652,0,7)`) or the name of a color

All these instructions are optional, but must be at the beginning of a line. After the keyword there must be a space followed by the value.  
If you want you can put the value between quotation marks (`"value"`/`'value'`) but you are not required to do so.

### Text

You may structure your text into multiple paragraphs, discord calls this 'fields'.
Each paragraph can have a heading and some content.
If you want you can have either up to 3 paragraphs [near each other](images/embed_in_line.png) (let's call them `in line`) or all paragraphs [above each other](images/embed.png).

Structuring your text in paragraphs is pretty simple, just start a line with a title with a `#` followed by the title.  
For in line paragraphs just use two (`##`).  
Look at the example for a detailed look.

In your text you may use disords [formatting](https://support.discordapp.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-) as usual including mentions and the default emoticons (sadly custom ones are not supported 😕).  
In addition you can use named links, for example `[click me](http://whatthefuckshouldimakefordinner.com)` will result in [click me](http://whatthefuckshouldimakefordinner.com).  

