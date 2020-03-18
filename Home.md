A plugin to show one article inside another, replaceable text like some instructions or terms can be shown inside any article. Include this code {article=Article ID}

or {article=Article ID,| any field |}

Field is an optional value of any field from #__content table like title, introtext, fulltext, metakey, metadesc, created, created_by, modified, hits etc.

For example you publish the same text on several pages, and every time when you need to make changes in that text you have to change all the pages with this text. But now you have this Place an Article Plugin, so the advantage of the plugn is

1. You make changes in one article, and these changes appear automatically in all webpages that refers to that text.

2. Save time = save money.

Get entire article example:

<div style="width: 500px; height: 200px; overflow: auto; background-color: white;">{article=15}</div>