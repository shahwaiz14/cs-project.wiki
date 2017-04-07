My take away from that article was the following pagination spec:
1.	should be functional, simple, and elegant
2.	should include prev/next and first/last as needed
3.	visible only when applicable, hidden otherwise
4.	don’t show prev when on the first page
5.	don’t show next when on the last page
6.	don’t show page numbers when only two pages (only show prev/next)
7.	don’t show first when page 1 is visible in pagination
8.	don’t show last when the last page is visible in pagination
9.	clearly show the currently selected page (with the exception of the 2 page simplified view)
10.	when there are more pages than the maximum page #s shown, then the currently selected page should be intelligently centered
