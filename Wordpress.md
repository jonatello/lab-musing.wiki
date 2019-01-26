Random troubleshooting notes for Wordpress

## MySQL Notes

To update the site and home URL directly via the database (can also be set via "define" parameter in wp-config.php) log into MySQL, and run the following commands to use the database (assuming it's called "example") and update the 2 options by their name

`use example`e

`update wp_options set option_value = 'https://example.com' where option_name = 'home';`

`update wp_options set option_value = 'https://example.com' where option_name = 'siteurl';`