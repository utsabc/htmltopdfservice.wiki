## Welcome to the htmltopdfservice wiki!


### Online HTML-PDF parser
_Developed by Utsab Chowdhury, July 2020_
***


**Convamatic** is an online solution for generating RTF Pdf files using html as input, which uses REST to generate effective results, without any service integration.


> Future release features
> * Async support for better service resource optimization
> * Support for bulk processing
> * Other format conversion support (Ex: Microsoft Word doc/Other RTF to PDF/HTML..etc)


## New feature updates
Added UI for generating pdf on the fly using RTF editor (CK editor) users can now add image and generate pdf with the image content in it, the application link listed below. 

> Technologies used
> * Java 8
> * Spring Boot
> * Maven
> * Jsoup
> * Openhtmltopdf
> * React
> * Ck editor 5

### Try it out

[Application](https://convamatic.herokuapp.com/)

[Swagger](https://convamatic.herokuapp.com/swagger-ui.html#)

> Currently the service is deployed in a free tier dyno of Heroku so it might take some time to startup(1-2mins) once it switches to idle mode. Please be patient