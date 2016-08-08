# Welcome to the core wiki!

## git cheat sheet

Push after successfull release (for pushing tags created by the release:perform)

    git push --follow-tags

## maven cheat sheet

Set next version (when the next version set during release:prepare is not valid anymore)

    mvn versions:set -DnewVersion=xxx-SNAPSHOT

Prepare the release :

    mvn release:prepare -DpushChanges=false

Perform the release : 

    mvn release:perform -P deploy2central -DlocalCheckout=true

Push after successfull release : 

    git push --follow-tags