Here you can find ubiquitous language -- dictionary with terms, which will be used in documentation, code and other places.

The ubiquitous language is divided by bounded context, where there are no contradictions in terms.
# Table of content
- [Web application context](#web-application-context)

# Web application context
### Book's meta
- Data, which contains main information about book (like title, author and etc).
- It will be usually used for displaying lists of books in user applications.
- Not confuse with [book's profile](#books-profile).

### Book's profile
- Data, which contains whole information about book (except for content) like title, author, description, size, number of readers and etc. Moreover it contains links on popular comments and quotes.
- It will be used for displaying profile in user applications.
- Not confuse with [book's meta](#books-meta).