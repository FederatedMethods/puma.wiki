This page looks into Issue # 11 "Some citation api calls return multiple values bug".

# Symptoms

Some of the Scopus API citation requests return multiple values for the cited-by count.

# Investigation

In an attempt to work out the cause of the problem I logged multiple values being returned as an error so I could get the details of the paper from the error page. 

I manually made the API request on some of the affected papers. For example, I went to this page: [DOI(10.1038/ng.714)](http://api.elsevier.com/content/search/scopus?start=0&count=25&query=DOI(10.1038/ng.714)&apiKey=8024d746590aade6be6856a22a734783&field=citedby-count). You can see that there are to two entries returned with two different Scopus IDs. This seems to suggest that they are returning two independent papers for one DOI. I then made API requests for the two papers by going to the links that are returned in the `<prism:url>` tags to see what these papers actually are. For both I visited the human readable pages given by the `<link rel="scopus">` tags.

The two Scopus pages show that these are two completely independent articles [Article 1](https://www.scopus.com/record/display.uri?eid=2-s2.0-0034863683&origin=inward&txGid=0) and [Article 2](https://www.scopus.com/record/display.uri?eid=2-s2.0-84947899470&origin=inward&txGid=0). In the example they are both from the journal "Nature Genetics" but the problem occurs with articles other journals. Scopus shows the DOIs as being the same. In this example the papers were published 9 years apart, although with other articles that have this problem the time gap varies. For journals that use the year as part of the DOI the problem occurs for articles in the same year.

# Cause

Initially I thought that it must be that Scopus has the wrong DOI values recorded but I went to the journals webpage for the articles [Article 1](http://www.nature.com/ng/journal/v29/n1/full/ng714.html) and [Article 2](http://www.nature.com/ng/journal/v42/n12/full/ng.714.html) which listed them as having the same DOI. This seems to be a problem for the other journals as well. So the problem appears to be coming from the journals themselves rather than from Scopus.

# Temporary Solution

As a temporary fix the Scopus requests are now done using the PMID first and then the DOI and this has brought the number of errors down from 9 to 2 although the duplicated DOI problem still remains.

I have sent a support ticket to Nature Genetics (They seem to be most effected).

**UPDATE**
I have heard back from nature and they have pointed out the DOIs are different. One DOI has a "." between ng and 714 and the other does not. Knowing this I played around with the Scopus API request string and it appears that they ignore all punctuation from the DOI when you make a request.

I have contacted Scopus and they have passed the issue on to their support team. But if it is not something they can change then I think the solution will be to look through the data that is returned by the request and try to match the DOIs to get the correct paper.