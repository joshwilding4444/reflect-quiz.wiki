Tips and Tricks
================
Adding a New Feature to Your Branch
-----------------------------------
     $ git checkout -b myFeature dev

Creates MyFeature branch off dev. Do your work and then

     $ git commit -am "Your message"

Now merge your changes to dev without a fast-forward (Looks like [this](https://i.stack.imgur.com/FMD5h.png))

     $ git checkout dev    
     $ git merge --no-ff myFeature

Now push changes to the server, can ignore `$git push origin myFeature` if branch no longer needed within online repository

     $ git push origin dev    
     $ git push origin myFeature

Git Tagging for Commits
-----------------------------------------
Create an annotated tag

     $ git tag -a <tag> -m "my tag messsage"

List all tags or by wildcard pattern.

     $ git tag
     $ git tag -l "x.y.*"
     x.y.1
     x.y.1-2
     x.y.2.1

Look at commits for a given tag

     $ git show <tag>

Pushing specific tag to repository, or push all tags

     $ git push origin <tag>
     $ git push origin --tags

