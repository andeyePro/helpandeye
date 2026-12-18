# Manual tests

Checks that need eyes, ears or hands. Run the relevant sections on real hardware before a pull
request is merged, and record the commit you tested.

No hardware tests yet: the first hardware prototype will add them. Each new behaviour adds its own
section here in the same commit.

## Website

1. Open https://help.andeye.com/no-such-page (or the branch's `workers.dev` preview with the same
   path). The page says "This page isn't here", shows the Help&I mark, and its button goes to the
   home page. Below the button it says that Help&I does not replace 999. The browser's developer
   tools show status 404, not 200.
