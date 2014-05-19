This job parameter is similar to the Uno Choice Cascade Dynamic Choice Parameter. But it doesn't exactly provide a job parameter. Instead, it provides a reference for choosing the right parameters. 

You will have to provide a Groovy Script that can be used to compose different elements. Namely:

- An input text box (<input value="" >). The Groovy script must return a String.
- An ordered list (<ol></ol>). The Groovy script must return a List.
- An unordered list (<ul></ul>). The Groovy script must return a List.
- Custom formatted HTML (you name it). The Groovy script must return a String (you can include any HTML tags here, e.g.: some <table>, or a <form> to another web site)
- A simple image gallery (we will explain this one later)

