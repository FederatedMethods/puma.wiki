This page looks into Issue # 11 "Some citation api calls return multiple values bug".

# Symptoms

Some of the Scopus API citation requests return multiple values for the cited-by count.

# Investigation

In an attempt to work out the cause of the problem I logged multiple values being returned as an error so I could get the details of the paper from the error page. I manually made the API request on some of the affected papers. For example, I went to this page: [DOI(10.1038/ng.714)](http://api.elsevier.com/content/search/scopus?start=0&count=25&query=DOI(10.1038/ng.714)&apiKey=8024d746590aade6be6856a22a734783&field=citedby-count)

# Cause

# Temporary Solution