# Bi-Directional Linking
Create a bi-directional link between two selected words or phrases, either across pages or on the same page.
This makes it easy to navigate back and forth between to points in your content. This is invoked as two
commands, the first to mark the first word or phrase and the second to select and create the link with the
second words or phrase.

## Start Bidirectional Link
Select a word or phrase in a one paragraph as an anchor point and run Start Bidirectional Link.
Complete the linking by running the Finish Bidirectional Link command.

## Finish Bidirectional Link
Once an anchor is set using the Start Bidirectional Link command, select a second word or phrase within
a different paragraph on the same page or a within a paragraph on a different page and run Finish Bidirectional
Link. The anchor phrase is hyperlinked to the final phrase and vice versa.

## Link References To This Page
This is an automated approach to bidirectional linking based on the title of a page. It discovers all mentions of
the title of the current page on other pages and creates bi-directional reference links between the two. 
Also, a _Linked References_ index is appended to this page with links back to all referring pages. 
If the current page title is prefaced with emojis or has a date prefix of the form yyyy-mm-dd then those
parts are ignored and the remainder of the title is used to search for back references.

Clicking the [Refresh] link next to the _Linked References_ index will rescan pages and rebuild the paragraph.

This uses the built-in OneNote search engine. This engine is notoriously inaccurate. If you know there are 
pages that reference this page but they are not included in the _Linked References_ index then consider 
either using the _Include unindexed pages_ options or 
[rebuilding the Windows Search index or deleting the OneNote cache](Troubleshooting#search-is-flaky).

## Refresh Page References
After changing the name of a page that is referenced by other pages, this command will
update the hyperlinked text on those referring pages with the new title of the current page.
See the note above about the OneNote search engine.

# Footnotes
Footnote are limited to on-page references. OneMore keeps track of footnotes and will automatically
reorder them to keep them numbered sequentially from the top of the page. If you delete a footnote,
it again will renumber the remaining footnotes so there are no numbering gaps.

## Add Footnote (Ctrl + Alt + F)
You can add a footnote anywhere on the page and a reference label is inserted at the current
cursor location and a footnote is added to the bottom of the page. You can then edit the
text in that footnote to your heart's desire. Text colors are based on the page background color.

> ![Footnotes](images/Footnotes.png)

Note that footnotes are hyperlinked so you jump from the content body down to the text
of a footnote or back up again to the content that references a particular footnote.

Note also that you cannot use hard carriage returns within the text of a footnote (Enter).
Instead, use soft carriage returns (Shift+Enter) to insert line breaks and empty lines.

## Refresh Footnotes
Refreshes all footnote references on the page so their numbers are sequential on the page. 
This is useful when moving content up or down the page.

## Remove Footnote (Ctrl + Shift + F)
And if you no longer want a footnote, place the cursor over the label or over the footnote
text at the bottom of the page and click the *Remove footnote* command. Voila!

# Additional Reference Commands

## Create Page Map
Generates a report showing all pages that contain links to other pages. This can be
scope to the current section, current notebook, or all notebooks. The report is produced
as a new page in the current section.

By default, links are scanned within the chosen scope, e.g. just the current section.
If you want to include links beyond the current scope, check the _Include cross-notebook
references_ checkbox. Depending on the number of pages and notebooks, this can be time consuming.

## Embed Page and Update Embedded Pages
There are time when you have a snippet of content that you want to repeat on other pages. The _Embed Page_ command embeds the contents of a selected page into the current page at the cursor location. The embedded content is wrapped in a single-cell table with a visible border to indicate that it is embedded content. Click the [Refresh] link in the upper right of the table cell to refresh the embedded contents and synchronize with any changes from the source page. 

Note that this will only embed the first outline on the page; outlines are the boxes that appear and let you move content around the page. If you have a large and complex page with multiple outlines, it would be better to simply link to that page rather than embed its contents.

The _Update Embedded Pages_ command will refresh and resynchronize the content of all embedded pages on the current page.

## Insert QR Code
Converts selected text to a QR code and inserts the QR image into a new paragraph following the selected text. QR codes provide a convenient way to share passwords, Web addresses, any other data (up to 2000 characters).

## Replace URLs with Images
Replaces all or selected hyperlinked URLs that reference online images with those referred image. If the image cannot be downloaded, no changes are made. This will only affect URLs where you can read the Web address on the page; it skips URLs where the text differs from the actual address.

## Replace URLs with Web Page Titles
Automatically replaces all or selected hyperlinked URLs with the &lt;title> specified on the 
associated Web pages. This only affects URLs for which the displayed text is the same as the
link address, meaning if you've already customized the displayed text, OneMore will not alter
your changes.

For example, given this URL on a OneNote page: [https://github.com/](https://github.com/)

it would be replaced with its hyperlinked title: [GitHub](https://github.com)
