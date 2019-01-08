**Before you start, you'll need:**

- [ ] A [working text editor](#) and [FTP access](#)
- [ ] A Git client, such as [Tower](http://www.git-tower.com/)
- [ ] Your very own [SSH key](https://help.github.com/articles/generating-ssh-keys/)
- [ ] [Node and Node Package Manager](https://nodejs.org/)

---

**In this document, we'll cover:**

**[Request and clone a new Git repository](#request-and-clone-a-new-git-repository)**

- [Ask for a new Git repository](#ask-for-a-new-git-repository)
- [Get the SSH clone URL](#get-the-ssh-clone-url)
- [Clone your repository to Tower](#clone-your-repository-to-tower)

**[Create the new Responsive theme](#create-the-new-responsive-theme)**

- [Get your starter files](#get-your-starter-files)
- [Update the files](#update-the-files)
	- [`css-dev/style.scss`](#css-devstylescss)
	- [`bower.json`](#bowerjson)
	- [`functions.php`](#functionsphp)
	- [`package.json`](#packagejson)
	- [`readme.md`](#readmemd)
	- [`screenshot.png`](#screenshotpng)
- [Install development dependencies](#install-development-dependencies)

**[Commit and push your changes to Git](#commit-and-push-your-changes-to-git)**

- [Stage your changes](#stage-your-changes)
- [Commit your changes](#commit-your-changes)
- [Push your changes](#push-your-changes)

**[Set up your user-facing documentation](#set-up-your-user-facing-documentation)**

---
<br>

# Request and clone a new Git repository

To track your changes, Tower needs to know two things - what Git repository it should compare your code to, and where your code lives on your computer. These steps take care of that.

#### Ask for a new Git repository

Request a new Git repository in [#interactive-design](https://buweb.slack.com/messages/interactive-design/). This is what Tower will look at to see if you've made any changes in your code on your machine.

> **Example:** "Can I get a new Git repository for r-research?"
> Always prefix your child theme names with `r-`, and use a name that makes sense for the project. When in doubt, take a look at your URL and see what the site name is.

#### Get the SSH clone URL

You will be sent a URL to a shiny, new, blank Git repository. Go to your new repository and find the SSH clone URL to the right. Copy this URL (be sure it's not HTTPS).

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/ssh.jpg]]

#### Clone your repository to Tower

In Tower, go to your Repositories pane, and hit "Clone". Enter your SSH URL in the dialog that comes up. You should see something akin to the following screen:

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/tower-clone.jpg]]

If you don't have anything under SSH-Keyfile, now is a good time to [generate that SSH key](https://help.github.com/articles/generating-ssh-keys/). You can check if you have an SSH key [here](https://github.com/settings/keys).

Once you have everything as you like it, go ahead and hit clone.

> **Why can't I use the https URL?** Security, yo.

<br>

# Create the new Responsive theme

Even though you cloned the new repository, you still don't have any files to edit. That's because the repository you just cloned from is blank. It's up to you to add files - the new child theme - to your repository.

#### Get your starter files

Download and unzip the [responsive-starter theme](https://github.com/bu-ist/responsive-child-starter/tree/master) into the same folder you cloned your new Git repository into. This gives you some base files to start your new theme.

> It’s best to always download directly from the [responsive-starter theme](https://github.com/bu-ist/responsive-child-starter/tree/master) so that you are always starting with the latest version of Responsive.

#### Update the files

Update the following files with these items:

##### `css-dev/style.scss`

- [ ] `Theme Name:` Replace "Responsive Child Starter" with the theme name you want to show in the Wordpress admin. Use this convention: Your Name Here (R)
- [ ] `Description:` Replace "Enter child theme description here" with the description you want to show in the Wordpress admin. Use this convention: A Responsive Framework child theme for Your Theme Name

##### `bower.json`
- [ ] Replace "responsive-child-starter" with your theme name (r-yournamehere)
- [ ] Replace `develop` in the dependencies line with the number of the [latest release of Responsive Foundation](https://github.com/bu-ist/responsive-foundation/releases). For example, if the latest version number is `1.4.0`, your line might look like this: https://github.com/bu-ist/r-sed/blob/master/bower.json

##### `functions.php`
- [ ] Update the `define( 'RESPONSIVE_THEME_VERSION', '1.0.0' );` statement to reflect the version of the Responsive Framework you'd like to use. Usually, this is the current version. [See version notes here.](https://github.com/bu-ist/responsive-framework-1x/blob/master/CHANGELOG.md)

##### `package.json`
- [ ] `"name":` Replace "responsive-child-starter" with your theme name (r-yournamehere)
- [ ] `"description":` Replace "A starting point for Responsive Framework child themes." with the same description you used above
- [ ] `"repository":` Replace "https://github.com/bu-ist/responsive-child-starter/" with the URL to your repository
- [ ] `"contributors":` Replace `"Your Name <you@bu.edu>"` with your name and email address

> **Adding contributors:** This is your - and your friendly coworkers' - time to shine! You can add more than one contributor - just separate email/name pairs with a comma. For example, you might know a designer or developer who will be working on the theme with you later. Now is a good time to add them so you don't forget.

##### `readme.md`

Update this file with a summary of what site your theme is for and what functionality your theme adds, if any.

##### `screenshot.png`

Don't forget to add a screenshot of the final design! No one likes to see an empty thumbnail in the Wordpress theme directory. Do yourself a favor and make one now from your homepage mockup. See Wordpress's [screenshot recommendations](https://codex.wordpress.org/Theme_Development#Screenshot) for more information.

> **What about bower_components?** You don’t need to update anything within the bower_components folder. These are files the rest of your theme is dependent on. In general, it’s best to leave these files alone so that you can update the Responsive framework without worrying about overwriting something you’ve done.

####Install development dependencies

Just as you should always get the newest version of the starter theme, you should always get the latest version of Node Package Manager, Bundler, and Bower.

In Terminal:

Change to the folder that holds your theme code. You can do this by typing `cd`, and then go to Finder and drag and drop the theme code folder into your Terminal window, like so:

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/terminal-drag.gif]]

Press enter, then run the following commands one by one:

```
sudo npm install
bundle install
bower install
```
This will install your dependencies. Once everything has successfully installed, run the following command:
```
grunt build
```
This takes care of your initial build. You should see several new files, including `style.css`, `style.css.map`, and a number of similar files. If you don’t encounter any errors (warnings are okay), continue on.

<br>

# Commit and push your changes to Git

#### Stage your changes

Before you can commit your new files to Git, you'll need to stage your changes. As you work on your theme, staging will give you an opportunity to review the changes in the code before committing them.

- In Tower, within your Working Copy, you should see a number of new changes ready to stage and commit.
- Stage your changes by clicking “Stage All”.

> There isn’t a need to review your files at this point, but it can be helpful in future stage/commits to look at your changes before you write your commit subject if you didn’t commit for a while and forgot what you worked on.

#### Commit your changes

Write a brief, but descriptive commit subject. In this case, use “Initial commit”. You don't need to fill out the detailed description.

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/tower-commit.jpg]]

> In future commits, it’s good to have a descriptive commit subject so that if you ever need to roll back your changes, it’s easy to see exactly what point you need to roll back to.

> You can commit as frequently or infrequently as you like, but a good guideline is to commit each time you switch from working on one “part” of the site to another. For example, if I were working on styles for the primary navigation for a while, and then decided I wanted to work on the homepage for a while, I’d probably do a commit after I finished my navigation work, but before I started my homepage stuff.

Once you're ready, click “Commit”. This will commit your changes to your local repository.

#### Push your changes

Once you’re ready to make your changes available to others, you’ll want to push them. Now is a good time to push your initial commit by clicking “Push” at the top of the page.

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/tower-push.png]]

You’ll see a dialog with some options. You can leave all these options alone and keep going. You’ll see this each time you do your first push to a new repository.

[[https://github.com/bu-ist/responsive-framework-1x/wiki/assets/publish-branch.png]]

Push your changes each time you’d like them to be available to other designers and developers. **This isn’t the same as making them live on a site** - you’ll still need to either [upload your files to NM](#) (when you’re developing the site on our test servers) or [request a deploy](#) (when you want the changes to show up on staging or the live site).

<br>

# Set up your user-facing documentation

Finally, you'll want to set up user-facing documentation right away so you can document your theme as you go. The freshest base documentation is always available at http://wpdocs.bu.edu/. Clone that site to http://wpdocs.bu.edu/your-theme-name and have a developer set up a documentation link in your admin bar. When your theme is close to done, finalize your custom documentation and apply your new theme. It's as easy as that!