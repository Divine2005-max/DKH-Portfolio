DKH Portfolio Manager

Preview: open index.html. Management requires a hosted GitHub repository and a fine-grained GitHub token with Contents read/write access limited to that repository.

1. Create a GitHub repository and upload ALL extracted files (index.html, manager.html, projects.js, site-settings.js and assets/).
2. In repository Settings > Pages, deploy from branch main / root.
3. Open the published site, then manager.html. Connect with owner, repo, branch main, blank folder, and a fine-grained token. Use a short expiry. Never share your token.
4. Add/edit projects or website settings (logo, portrait, text, workflow). Save to draft then Publish. GitHub Pages rebuilds after commits.

The manager is a client-side editor, not a login system. Anyone can open it, but publishing requires a token with repository write access. Tokens stay in memory; disconnect when finished. Do not put tokens in source files. Use a private repository only if your hosting plan supports it; public repositories expose source and images. Changes are committed separately; if publishing fails, reload and check the repository before retrying. Local file previews may encounter browser restrictions; use the hosted site for editing.
