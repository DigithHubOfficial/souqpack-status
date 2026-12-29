# souqpack-status

Remote on/off switch for souqpack.com.

- To **CLOSE** the site: open `status.json`, change `"locked": false` to `"locked": true`, and commit.
- To **OPEN** it again: change it back to `"locked": false`.

The change reaches the live site within a few minutes.
Keep this repository **public** so the site can read the file without a login.
You can edit the two `message` lines to change what visitors see while it is closed.
