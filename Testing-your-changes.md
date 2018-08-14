# Figure out what sites your changes will affect

You should start by writing a plain list of things your change might have an effect on. For example, when we [fixed the issue with posts not receiving the sitewide content banner](https://github.com/bu-ist/content-banner/pull/8), we said that this change will probably affect:

* Sites that have a sitewide content banner defined

## Networks you should check

Networks should be checked/vetted in this order:

* bu.edu
* sites.bu.edu
* bumc.bu.edu
* www-staging.bu.edu
* sites-staging.bu.edu
* nm.cms-devl.bu.edu (low priority as these sites are still in development)

Now that we know that, we know we need to test all of those sites, the big editorial properties (Bostonia, Research, BU Today), which should always be tested with any change that goes out, and 1-2 regular Responsive sites that shouldn't be affected.

# Use `wp-cli` to grab affected sites and additional information

[`wp-cli`](http://wp-cli.org/) is very powerful, but for testing, all we need to do is ask WordPress if a site has a certain trait, and if it does, to return some information on it. For the most part, you'll be using [`wp site list`](http://wp-cli.org/commands/site/list/) to get a list of all the sites in one of our networks, and [`wp option get`](http://wp-cli.org/commands/option/get/) and [`wp plugin get`](http://wp-cli.org/commands/plugin/get/) to check that list of sites for certain plugins or options.

You might want to write a bash script to make things a little easier on yourself. Here's an example one that looks at all sites based on the Responsive Framework in `nm`, and then tells us whether or not they use Custom CSS, whether they're using the front page blog option, and gives us a list of admin emails to contact so we can let them know a change will be coming soon. All that information is gathered up in a handy spreadsheet so you can keep track of things.

```bash
#!/bin/bash
# Usage:
# cd to the directory that holds the testing scripts on your machine
# ssh username@ist-wp-app-devl01.bu.edu sh -s < active_plugin.sh > Results/results.csv
# Network IDs: 39 for nm

cd /var/www/sandboxes/responsi/current || exit 1

echo "Name", "Theme", "Front Page Usage", "Custom CSS", "Admin Email", "URL";

for site in $(wp site list --network=39 --field=url --skip-packages --skip-plugins --skip-themes);
do
	if [ "$(wp option get template --url=$site --skip-packages --skip-plugins --skip-themes)" == "responsive-framework" ]
		then
			echo `wp option get blogname --url=$site --skip-packages --skip-plugins --skip-themes`, `wp option get current_theme --url=$site --skip-packages --skip-plugins --skip-themes`, `wp option get show_on_front --url=$site --skip-packages --skip-plugins --skip-themes`, `wp plugin get --field=status bu-custom-css --url=$site --skip-packages --skip-plugins --skip-themes`, `wp option get admin_email --url=$site --skip-packages --skip-plugins --skip-themes`, $site;
	fi
done
```

# Clone affected sites to the Responsive sandbox

You'll want to batch clone the sites you found with `wp-cli` to `responsi.cms-devl.bu.edu` to make sure nothing in your changes breaks them. You can use the [clone-blog-wp.php](https://github.com/bu-ist/bu-scripts/blob/master/clone-blog-wp.php) command line tool to do this.

### Basic usage

You can do a test run of this script by updating the Kitchen Sink site on `nm`. You'll need your used ID, which you can get by going to the Network Admin Jobs monitor and hovering over a site you've cloned over.

```bash
ssh yourusername@ist-wp-app-devl01.bu.edu

cd /var/www/sandboxes/nm/current/bu-scripts

php clone-blog-wp.php --source 'http://responsi.cms-devl.bu.edu/kitchensink/' --destination 'http://nm.cms-devl.bu.edu/kitchensink/' --user-id '####' --force
```

If you can clone sites, you should have permission to use this. If not, ask in `#webteam` on Slack and post the error you get back. You may need to update the `bu-scripts` folder using `svn update`.

### Advanced usage

You can write your own `bash` script to run through multiple sites to clone over. The script will work through and clone sites one at a time, so there's no need to worry about adding a bunch.

Some of the advanced options available to you in this script:

* `--source`
This is the full source URL for the blog we are copying from.
* `--destination`
This is the full source URL for the blog we are copying to.
* `--user-id`
This is the numeric user ID of the WordPress user that will own the site.  This is necessary for
creating any new site, but will be overridden by the source blog's settings.  Thus it is only
particularly important that this ID exist.
* `--force`
This will erase the destination blog and replace it with the source blog.
* `--stylesheet`
The stylesheet (theme directory name) to switch the cloned blog to after clone.
* `--title`
The title of the new blog.  This is helpful when you are copying a blog, but want to have the title of the blog changed.
* `--copy-users`
Include if you would like to copy the current users of the blog.  Defaults to not copying users.
* `--user`
Adds users to a given role.  <role_name> should be "site_admin", "lead_editor", and so on.


# Run screenshot testing to narrow down the pool

Now that you've got a giant bunch of sites to test, let's narrow them down. We use a screenshot testing and comparison tool, [`bu-webdiff`](https://github.com/bu-ist/bu-webdiff), to do this.

Once everything is all set, grab screenshots from live in one folder, and the Responsive sandbox in another, as described [here](https://github.com/bu-ist/bu-webdiff#grabbing--comparing). Then, use the compare script to find ones that don't match. If any of them differ, you'll get a list of URLs back that you should review and manually test.

Keep in mind you'll likely need to compare specific pages, like two taxonomy pages. Think carefully about the main types of pages that your change should affect, and test each.