# Publish the retirement notice without a binary release

Prepared on 1 December 2026. No SVN commit, GitHub merge, WordPress publication or directory closure has been performed by this change.

The installed plugin stores generated JSON inside its own replaceable `acf-json` directory. A routine plugin replacement can delete those files before newly installed migration code can run. Keep `Stable tag: 1.0.0` and the PHP `Version: 1.0.0` unchanged. Do not create a new version, modify PHP, rebuild a ZIP or offer a farewell update. A readme notice cannot migrate users or guarantee that existing users see it.

The [Plugin Developer FAQ on readme-only updates](https://developer.wordpress.org/plugins/wordpress-org/plugin-developer-faq/#do-i-need-to-release-a-new-version-of-my-plugin-every-time-i-update-the-readme) permits readme-only changes without a new version and says to update trunk and tag folders. Normally stable tag 1.0.0 selects `tags/1.0.0/readme.txt`.

## Repository finding

The full checkout at revision 3838702 and `svn list -R` show an empty `tags/` directory. The only two repository log entries are the 2015 repository creation and initial commit; no `tags/1.0.0/readme.txt` exists to update. Only `trunk/readme.txt` can be edited within the authorized readme-only scope. A tag containing only a readme could become the selected stable package without any plugin code. Do not create that incomplete tag, copy executable files into a new tag, or change the stable tag to work around this finding. Resolve any directory display issue with Craig before publishing or closing the listing.

## Prepared working copy

Location: `~/Sites/wp-legacy-plugins/svn/acf-5-pro-json-storage`.

Review before publishing:

```sh
cd ~/Sites/wp-legacy-plugins/svn/acf-5-pro-json-storage
svn status
svn diff
```

Expected: only `M trunk/readme.txt`. The file is byte-identical to GitHub's `readme.txt`. No tag readme exists; the requested second edit is therefore unavailable. Preserve filename case and do not edit `README.md` in SVN.

After approval, the exact command for this prepared change is:

```sh
svn ci ~/Sites/wp-legacy-plugins/svn/acf-5-pro-json-storage/trunk/readme.txt -m "Add retirement notice and safe ACF JSON migration guidance (readme only)"
```

This command has not been run. It commits only the explicitly named readme. Recheck the diff immediately beforehand. Verify the public [plugin listing](https://wordpress.org/plugins/acf-5-pro-json-storage/) after processing, including its backup warning, and record the revision/date on issue #1. If the notice does not appear, stop before closure and investigate the missing stable tag. Do not test by replacing an installed plugin containing user JSON.

Then follow [closure.md](closure.md) for Craig's separate owner action. The tutorial is an unpublished draft and must not be linked as a published resource yet.
