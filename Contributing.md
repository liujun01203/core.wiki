### How you can contribute:
* [Report an issue on our bug tracker](https://github.com/owncloud/core/issues?state=open) 
* [Translate](https://github.com/owncloud/core/wiki/Translate) ownCloud to your language
* Help coding (see below) and check opportunities for contribution
* Develop Apps, if you’re looking for ideas you can check what users reported at the App Opportunities Page.
* Help out with the website and write documentation (contact tpn in the irc channel)
* Spread the word, tell your friends about it, write a blog post!
If you have any questions, [we are happy to help you](http://owncloud.org/contact/).

### Set up your development environment
1. Install git, for example by: `sudo apt-get install git`
2. Open a terminal and: `git clone git://github.com/owncloud/core.git`
3. Install ownCloud
4. Dive into the code!
If you are new to git, checkout the [GitHub help](https://help.github.com/).

### Contribution guidelines
* we use Github, get an account there and clone the ownCloud repository
* please check our planning page and ideally communicate your ideas to the [mailing list](https://mail.kde.org/mailman/listinfo/owncloud)
* fixes go directly to master, nevertheless they need to be tested thoroughly
* new features are always developed in a branch and only merged to master once they are fully done
when you are finished, use the merge request function on Gitorious. The other developers will look at it and give you feedback. Ideally also post your merge request to the mailing list to let people know.
* when you `git pull`, always `git pull --rebase` to not generate extra commits like: merged master into master

### Design guidelines
* Software should work. Only put features into master when they are complete. It’s better to not have a feature instead of having one that works poorly.
* Software should get out of the way. Do things automatically instead of offering configuration options.
* Software should be easy to use. Show only the most important elements. Secondary elements only on hover or via »Advanced« function.
* User data is sacred. Provide undo instead of asking for confirmation – [which might be dismissed](http://www.alistapart.com/articles/neveruseawarning/).
* The state of the application should be clear. If something loads, provide feedback.
* Do not adapt broken concepts (for example design of desktop apps) just for the sake of »consistency«. We provide a better interface.
* Regularly reset your installation to see how the first-run experience is like. And improve it.
* Ideally do [usability testing](http://jancborchardt.net/usability-in-free-software) to know how people use the software.
* For further UX principles, read [Alex Faaborg](http://uxmag.com/articles/quantifying-usability) from Mozilla.

### Coding guidelines
* use tabs, not spaces
* java doc style documentation always required!
* function names in camelCase starting with a lower character
* class names are CamelCase starting with an upper case character
* opening brackets in the same line as the statement
* closing brackets in a sepearate line
* no global variables
* no global functions
* double quotes in HTML, single quotes in JavaScript & PHP
* HTML should be HTML5 compliant
* CSS in single-line notation
* provide unit tests