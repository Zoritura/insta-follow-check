# Instagram Checker

A simple utility for comparing two Instagram data exports and sorting accounts into a few easy categories.

## What it does

- Reads exported follower and following JSON files in `string_list_data` or `label_values` format
- Reads the exported pending follow requests JSON file, including the `label_values` and `string_list_data` formats, when available
- Compares them and groups accounts into:
  - mutual followers
  - people you follow but who do not follow you back
  - people who follow you but whom you do not follow
  - follow requests you sent that are still pending
- Shows the results in a simple browser page

## How to use

1. Export your Instagram data from Instagram.
2. Put the downloaded JSON files in the same folder as the page.
3. Open the HTML file in a browser.
4. Upload `followers_1.json`, `following.json`, and optionally `pending_follow_requests.json`, then compare them.

## Notes

This tool works entirely on the local machine. It does not send your data anywhere.
# instagramcheck
