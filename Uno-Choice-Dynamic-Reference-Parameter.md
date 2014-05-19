This job parameter is similar to the Uno Choice Cascade Dynamic Choice Parameter. But it doesn't exactly provide a job parameter. Instead, it provides a reference for choosing the right parameters. 

You will have to provide a Groovy Script that can be used to compose different elements. Namely:

- An input text box (&lt;input value="" &gt;). The Groovy script must return a String.
- An ordered list (&lt;ol&gt;&lt;/ol&gt;). The Groovy script must return a List.
- An unordered list (&lt;ul&gt;&lt;/ul&gt;). The Groovy script must return a List.
- Custom formatted HTML (you name it). The Groovy script must return a String (you can include any HTML tags here, e.g.: some &lt;table&gt;, or a &lt;form&gt; to another web site)
- A simple image gallery (we will explain this one later)

