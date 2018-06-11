You can also use this script with the [Local by Flywheel](https://local.getflywheel.com/) app.

## # Installation
1 - Create a new site `wp-reference.test` in the Local by Flywheel app.

2 - Because new sites don't come with all dependencies for this script you'll have to run [this script](https://gist.github.com/keesiemeijer/a888f3d9609478b310c2d952644891ba) first.

3 - copy all files from this repository in the `app` directory of the site.

4 - Delete the `public` folder from your site.

5 - Change the variables in this script to this.
```
# Domain name
#
# Note: If edited, you'll need to edit it also in the vvv-hosts and the vvv-nginx.conf files as well.
# Default: "wp-reference.test"
REFERENCE_HOME_URL="wp-reference.test"


# Parse the source code with WP Parser when provisioning.
# Default: true
PARSE_SOURCE_CODE=false

# If set to true the --quick subcommand is added to the "wp parser" command.
# Default: false
WP_PARSER_QUICK_MODE=false

# Delete all tables in the database when provisioning (re-installs WP).
# Boolean value or 'empty'
#   If 'empty' is used all post data (posts, meta, terms etc) is deleted
# Default: false
RESET_WORDPRESS=true

# Update the assets when provisioning.
# Note:
#   Assets are deleted before being updated if set to true.
#
# Default: false
UPDATE_ASSETS=false

# The WordPress version (in the /source-code directory) to be parsed by the WP Parser.
#
# Note:
#   Use "latest" or a valid WordPress version in quotes (e.g. "4.4")
#   Deleting the /source-code dir will re-install WordPress (instead of updating it).
#   Use an empty string "" to not install/update WP in the /source-code dir. This Let's you parse other code than WP
#
# Default: "latest"
SOURCE_CODE_WP_VERSION=""

# Exclude external libraries when parsing (same as developer.wordpress.org).
# Default: true
EXCLUDE_WP_EXTERNAL_LIBS=true

# Theme used for the reference site.
# The theme needs to exist in the site's themes folder.
#
# Default: "default"
THEME="default"

# Database Name
#
# default: "wordpress-reference"
DB_NAME="local"

# Database root user
#
# Default: "root"
MYSQL_USER='root'

# Database root password
#
# Default: "root"
MYSQL_PASSWORD='root'
```
6 - Right click your site in the app and click "Open Site SSH"

7 - In the terminal go to your `/app` folder and run this script.

```
# Go to the /app directory
cd /app

# Setup your site
bash vvv-init.sh
```

Now your site is set up. Change the settings back to their defaults (or to your liking) and run the script again.

Happy parsing!


