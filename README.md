# Nine Volt Studio

A static GitHub Pages starter for https://ninevolt.games. Open index.html directly to preview it. No build step required.

## Publish with GitHub Desktop

1. Unzip the download and keep the ninevolt.games folder wherever you store your projects.
2. In GitHub Desktop, choose File → Add Local Repository and select that folder. When Desktop says it is not a Git repository, use its option to create a repository there. Commit the starter files if Desktop shows pending changes.
3. Publish this as a new public repository, with ninevolt.games as the suggested repo name. Use the GitHub account or organization that should own the site.
4. On GitHub, open the new repository's Settings → Pages. Select **Deploy from a branch**, then **main** and **/ (root)**. Save and confirm the custom domain is **ninevolt.games**. The root CNAME file already contains that value. Pull any commit GitHub creates before your next edit.

## Connect Porkbun

Verify ninevolt.games in the owning GitHub account or organization's **Settings → Pages** using the TXT record GitHub provides. Keep that TXT record in Porkbun. After the new repository has claimed the custom domain, open Porkbun's DNS panel for ninevolt.games and replace the current apex ALIAS and wildcard CNAME parking records pointing to pixie.porkbun.com with these records. In Porkbun, leave Host blank for apex entries.

| Type | Host | Answer |
| --- | --- | --- |
| A | blank | 185.199.108.153 |
| A | blank | 185.199.109.153 |
| A | blank | 185.199.110.153 |
| A | blank | 185.199.111.153 |
| CNAME | www | OWNER.github.io |

Replace OWNER with the GitHub user or organization that owns this new repository. Use the hostname alone, without a protocol or repository path. GitHub Pages will redirect www.ninevolt.games to ninevolt.games once both are configured. When GitHub's DNS check passes and **Enforce HTTPS** becomes available, turn it on and test both addresses.

[GitHub custom domain setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) · [Domain verification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
