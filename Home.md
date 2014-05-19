The Uno-Choice Plug-in provides job parameter types that are missing in other plug-ins. Its development is guided by the needs of researchers for their scientific workflows, but can also be used in Jenkins to build other kind of jobs.

## Job Parameter Types

Below you will find each job parameter, a short introduction and some screen shots and code snippets to help you. Please keep in mind that our idea is to either a) make this plug-in available in Jenkins update center or b) contribute to existing plug-ins. In the meantime follow [the instructions for using the BioUno update center](http://biouno.org/jenkins-update-site.html).

### Uno-Choice Dynamic Choice Parameter

This parameter is based on the Dynamic Choice Parameter, a job parameter from the Jenkins Dynamic Parameter Plug-in. The parameter is created based on the output of a Groovy script. This script is supposed to return a list, as in the example below:

<pre>
def fac(n) { n == 0 ? 1 : n * fac(n - 1) }
r = []
for (i in 1..10) {
  r.push(fac(i))
}
return r
</pre>

There are four supported HTML elements to be used to render these options with this job parameter: Single Select (produces a <select>), Multi Select (produces a <select multiple="multiple">), Radio Buttons (produces several <input type="radio">) and Check Boxes (<input type="checkbox">).

![](http://i.imgur.com/EuEGcLo.png)

The Uno-Choice Dynamic Choice Parameter has an additional option to allow users to specify multiple lines selects (i.e.: <select multiple="multiple">). Another difference with the original job parameter, is that this parameter is filterable. If the "Enable filters" option is checked, an extra input box will be displayed allowing users to filter the options.

![](http://i.imgur.com/Y7RrvRr.png)

### Uno-Choice Cascade Dynamic Choice Parameter

This parameter has the same features as the Uno-Choice Dynamic Choice Parameter, but with the *cascading* feature. This feature enables this plug-in to be re-rendered once one of its **referenced parameters** are changed (clicked, selected).

![](http://i.imgur.com/naJUmxM.png)

![](http://i.imgur.com/0r9496H.png)

<pre>
if (binding.variables.get('Gender') != null) {
  gender = binding.variables.get('Gender')
  if (gender == 'Male')
    return ['Waiter', 'Actor', 'Usher']
  else
    return ['Waitress', 'Actress', 'Usherette']
} else {
  return []
}
</pre>

You have to provide a comma separeted list of referenced parameters. These parameters must be present in the UI. Your Uno-Choice Cascade Dynamic Choice Parameter will look for each referenced parameter and will register an event listener. Once the referenced parameter changes, its name and value will be passed to the Groovy script as variables, and the script will be re-rendered. Finally, the options will be updated.

![](http://i.imgur.com/hSu913w.png)

