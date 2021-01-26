### Problem 

When using the "Import Remote Model to Workplace" feature in Archi 4.7 or later and accessing a version 4.6 model you get a pop-up dialogue that announces "Error in model" and then a list of the errors referring to relationships between elements. This is despite your model loading without any problems when using version 4.6 of Archi.

### What gives?

This happens because your model got corrupted at some point, but the older versions of Archi don't detect / trap these specific errors in the model. Archi 4.7 and later include better model validation controls and now won't allow you to load or save a corrupt model (one of the steps done automatically by coArchi).

### So how did my model get corrupted?

It's not possible to say exactly how your particular model became corrupted, however the following is a possible scenario:

* Two users work on a model which contains (between others) a relationship R from A to B
* User A creates a new view V using R, then publishes.
* User B changes R so that it now goes from A to C, then publishes.
* The result is a model in which a view V exists with a connection from A to B, this connection is related to relationship R which is between A and C !

### Plan of action

So we need to do the following steps to resolve this problem:

* Make a backup of Archi Model (just in case).
* Open the model on a machine running Archi 4.6.
* Use a script to identify what is wrong (faulty relationships) with the model.
* Document the model so we know how how to recreate the faulty relationships once they have been removed.
* Run the script again, but this time use it to remove the faulty relationships.
* Recreate the relationships in the model that were removed.
* Commit and publish the fixed model back into GitHub.
* Open the model on a machine running Archi 4.7 and make sure everything is now working.

### Step by Step

As always when trying to fix a problem, don't make it worse, so start by making sure you take a copy / backup of your Archi model.

Next on a machine that has Archi 4.6 and the jArchi script plugin open the offending model.

You now need to use a simple jArchi script that can identify what is wrong with the model and also remove the offending relationships from the model. Below is an example script provided by Jean-Baptiste Sarrodie that I used:

``` 
console.show();
console.clear();

$('view').find('relationship').each(function(connection) {
  var relation = connection.concept;
  var relationSource = relation.source;
  var relationTarget = relation.target;

  var connectionSource = connection.source.concept;
  var connectionTarget = connection.target.concept;
 
  if (connectionSource.id != relationSource.id || connectionTarget.id != relationTarget.id) {
    // Another approach could be to create another model relationship and to add it to the view instead of the unvalid one (more complicated to implement)
    console.log("In view \'", connection.view, "' : Visual connection", relation.type, " with id=", relation.id, " from ", connectionSource.type, " '", connectionSource.name, "' to ", connectionTarget.type, " '", connectionTarget.name, "' does not match underlying model relationship");
    // One way to solve the issue is to delete the visual connection:
    // connection.delete();
  }
});

console.log("End of validation");
``` 
Running this Jscript will provide you with list of views that have problems as well as the details of the relationship between the Source and Target in the console window. I recommend that you use this information and open each of views and save a PNG file for reference for when you need to recreate the relationship in the view. (File, Export, View As Image..)

Once you are confident you know what relationships in your model are causing problems, that you know how to recreate your view (should you have to) from your PNG snapshots, and you have a backup of you model you are ready for the next step.

Edit the script and this time change the `//connection.delete();` to `connection.delete();`, to remove the comment and re-run the script.
This time the offending relationships will be removed when the script runs.

#### Repairing the model

Now you should have a clean model, the next step is to add back in the relationships that you removed with the script. Once you have done this you can then save the model and commit the model back into your GIT repository and publish the changes.

#### Checking the fix

Finally, you can now open your model in Archi 4.7. This time you shouldn't get any errors.
