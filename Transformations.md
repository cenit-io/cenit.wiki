## Add a sequence of transforms (XSLT) to FLOW

One of the features more important that we need add are transformations as a final step in Flows.

For a Flow should be possible apply a sequence of transforms, for specify  transform we will use XSLT in this mode we continue using standards in Cenit.

The specification for XSLT 3.0 is http://www.w3.org/TR/xslt-30/

The session "XML representation of JSON" in the specification is very important for us.

With this approach we can transform 

   JSON to XML, 

as particular case

  JSON to JSON. 


## Testing the transformations

These transformations should be possible test, for this reason Model Schemas has a require field Sample Schema.

Additional ConnectionWebhook could has a Partial Schema that modify the original Model Schema in this case they should provide the sample partial schema too.

Then with the sample data and the transformation, should be possible run the test of the transformation.


## XSLT in Rails

Nokogiri is a gen widely used in Rails, because is a dependency of Capybara famous testing gem.

You can read more in http://craftingruby.com/posts/2014/01/14/transforming-xml-in-ruby-with-xslt-and-nokogiri.html

Sample code:

```ruby
require 'nokogiri'

document = Nokogiri::XML(File.read('input.xml'))
template = Nokogiri::XSLT(File.read('template.xslt'))

transformed_document = template.transform(document)

File.open('output.html', 'w').write(transformed_document)
```

With this approach is possible apply several transformations. 