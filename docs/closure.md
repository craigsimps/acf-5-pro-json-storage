# Close ACF 5 Pro JSON Storage after the retirement notice is available

Owner action only. This change prepares retirement; it does not request or perform directory closure or authorize contact with WordPress.org.

1. Review and merge the documentation PR when satisfied. Follow [release.md](release.md) to publish the readme-only notice, keeping stable tag and PHP version at 1.0.0. Do not make a farewell binary release: replacing the installed plugin directory can delete users' generated JSON.
2. Verify the public directory displays the backup warning and migration guidance. Record the SVN revision, verification date and the missing stable-tag finding on issue #1. The SVN repository currently has no `tags/1.0.0`; do not create an incomplete tag or silently retag the plugin. If directory parsing needs attention, resolve it with Craig before closure.
3. Read the current [Plugin Developer FAQ: How do I close my plugin?](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/#how-do-i-close-my-plugin). Closure is intended to be permanent. Keep migration instructions available independently of directory downloads.
4. Sign in as `craigsimps`, the plugin owner, and open [ACF 5 Pro JSON Storage → Advanced View](https://wordpress.org/plugins/acf-5-pro-json-storage/advanced/). Scroll to **CLOSE THIS PLUGIN**, read the warning, and use the owner closure control if you decide to proceed.
5. If the owner control is unavailable, Craig should follow the FAQ's Plugins Team route himself, using `plugins@wordpress.org` from his account email. Identify `acf-5-pro-json-storage`, permanent retirement, the readme-only notice and the reason for avoiding a binary update. The FAQ requires team contact for plugins with more than 10,000 users. Reuse an existing case thread and do not send credentials.
6. After closure is confirmed, record its date and confirmation link or reference on issue #1. Only then describe the listing as closed.

Closure stops directory downloads and new installations; SVN remains accessible. It does not remove installed copies, back up JSON or migrate sites. Users must copy their plugin `acf-json` folder to a replacement location, verify groups, fields and saves with the old plugin inactive, and retain file and database backups. Do not delete SVN history or tags.
