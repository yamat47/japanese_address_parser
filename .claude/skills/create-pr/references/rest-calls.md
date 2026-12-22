# The same calls over REST

Used by the create-pr skill where `gh pr` is refused and `gh api` is answered.

| Step | Instead of | Run |
| --- | --- | --- |
| 5 | `gh pr list --head` | `gh api 'repos/<owner>/<repo>/pulls?state=open&head=<owner>:<branch>' --jq '.[] \| {number, title, html_url}'` |
| 8e | `gh pr create --draft` | `gh api repos/<owner>/<repo>/pulls -f title='<title>' -f head='<branch>' -f base='<base>' -F draft=true -F body=@<body-file> --jq .html_url` |

`<owner>` in the `head` filter is the owner of the repository the branch was pushed to. Screenshots cannot be attached this way ([evidence.md](evidence.md), step 2).
