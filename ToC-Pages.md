# ToC Pages
Back in the days of paper many physical books had a table of contents which included page numbers because paper didn't support links. The `-t` or `--tocpages` argument lets us use this ancient knowledge to guarantee that our generated page numbers don't get too inaccurate.  
The only requirement is that our ebook has a functioning table of contents as well.
The argument accepts a list of page numbers, each corresponding to a chapter.

In this example we have a book with 100 pages and 5 chapters and we know that the chapters begin on page 5, 20, 50, 70 and 90 respectively:
```powershell
py .\page_approximator.py ".\book.epub" 100 --tocpages 5 20 50 70 90
```

Now that we can map those pages to specific parts of the book using the toc.ncx/nav.xhtml of the file the script only needs to interpolate page numbers in the ranges between those known pages, increasing the accuracy immensely.

It's required that the number of the `--tocpages` list matches the number of content markers in the ebook. If they do not match, the script will abort and show a message listing all entries in the table of contents for reference.  
Chapters can be skipped by putting a 0 in their position.
Should we only want to map every second chapter we can modify our previous example to this:
```powershell
py .\page_approximator.py ".\book.epub" 100 --tocpages 5 0 50 0 90
```

If one of the entries in the `--tocpages` list specifies page 1, and the location of that file is not the absolute beginning of the book, the script will automatically add a "0th" page onto which all content before the actual first page will be pushed.  
According to "proper" publishing convention the front matter before page 1 should be numbered in Roman numerals, which is the subject of the next section.