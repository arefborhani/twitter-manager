# Twitter Manager

Browser console scripts for cleaning up a Twitter (X) account.

| Script | What it does | Page to open |
| --- | --- | --- |
| `unfollowedUsers.js` | Unfollows every account that does not follow you back | Your **Following** list |
| `deletedTweets.js` | Deletes your tweets and undoes your retweets | Your profile, **Posts** tab |
| `deletedLikes.js` | Removes your likes | Your profile, **Likes** tab |

## Usage

1. Log in to Twitter in your browser (Chrome is recommended) and open the page listed for the script you want to run.
2. Open the developer console:
   - Windows / Linux: `Ctrl + Shift + J`
   - macOS: `Cmd + Option + J`
3. Copy the full contents of the script, paste it into the console and press `Enter`.

If the console shows a **"Paste is not allowed"** warning, type `allow pasting`, press `Enter`, then paste the script again.

## Settings

Each script has a `timeout` variable at the top, in seconds (default `5`). The script repeats its work at this interval and scrolls down to load more items.

If you hit rate limits or are processing a large number of items, raise it to `10` or `15`.

## Notes

- **Stop a script:** refresh the page (`F5`).
- **Test first:** run a script briefly on a few items to check it works before letting it run on everything.
- The scripts depend on Twitter's page layout and English UI labels (for example, the **Delete** menu item). If Twitter changes its interface or your account uses another language, they may stop working.
- These actions cannot be undone. Use the scripts at your own risk and follow Twitter's rules.
