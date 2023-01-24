# Installation & Quickstart
1. Install the package with composer: ``composer require jamesshaver/phpcrawl``

2. Include the phpcrawl-mainclass to your script or project. It is located in the "libs"-path of the package.
`include("libs/PHPCrawler.class.php");`

There are no other includes needed.
3. Extend the phpcrawler-class and override the [handleDocumentInfo] method with your own code to process the information of every document the crawler finds on its way.
```
class MyCrawler extends PHPCrawler
{
  function handleDocumentInfo(PHPCrawlerDocumentInfo $PageInfo)
  {
    // Your code comes here!
    // Do something with the $PageInfo-object that
    // contains all information about the currently 
    // received document.

    // As example we just print out the URL of the document
    echo $PageInfo->url."\n";
  }
}
```
For a list of all available information about a page or file within the [handleDocumentInfo]-method see the [PHPCrawlerDocumentInfo]-reference.

Create an instance of that class in your script or project, define the behaviour of the crawler and start the crawling-process.
```
$crawler = new MyCrawler();
$crawler->setURL("www.foo.com");
$crawler->addContentTypeReceiveRule("#text/html#");
// ...

$crawler->go(); 

```
For a list of all available setup-options/methods of the crawler take a look at the [PHPCrawler]-classreference.