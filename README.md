# Hacker News in Docker Sandboxes

Review launch feedback without signing in. This local mixin adds HTTPS access to news.ycombinator.com, hn.algolia.com. Existing sandbox rules still apply. The guidance asks for read-only use. Network access permits writes too.

From this directory with sbx Display enabled, run

```sh
sbx kit validate ./hackernews &&
sbx create codex --name preview-hackernews --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 --kit ./hackernews &&
sbx run --name preview-hackernews
```

For an existing sandbox, run only the last line. Manual mode leaves browsing to you. Codex retains shell access to the sandbox profile. Keep credentials out of this test.

## Manual check

Start at [Hacker News](https://news.ycombinator.com/show). Open a Show HN comments link and check the title, author and replies. Try the footer search for Docker and open a matching discussion.

Use comments links for discussion. Search older threads at https://hn.algolia.com/. Cite the news.ycombinator.com/item?id= permalink and distinguish what the author said from what commenters inferred. External story sites are outside this kit.

For a synthesis test, paste the relevant public excerpts and links into chat with this prompt.

> Find two Show HN threads about containers. Link each discussion and quote one concrete user concern from each.

## Release status

Experimental. Anonymous HTTP checks covered the entry page or service. Account verification, challenges and session persistence still need interactive testing. Report issues with the step and hostname only. Keep credentials, cookies and redirect URLs private.
