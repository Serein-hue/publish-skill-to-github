---
name: publish-skill-to-github
description: Publish a local Codex or Agent Skill folder or ZIP to a new GitHub repository. Use when the user asks to inspect a Skill package, create a repository for it, push its files, and verify the requested visibility.
---

# Publish a Skill to GitHub

1. Identify the supplied archive or folder, target GitHub owner, and requested visibility. Use the owner's name and visibility from the current request. If the user only asks to review or package a Skill, stop after producing that local deliverable.
2. Extract ZIPs in a fresh workspace directory. Reject entries that escape it or represent links. Locate the Skill root by its SKILL.md, read the frontmatter, and check referenced files. If multiple distinct skills are present and the intended one is unclear, ask which to publish. Preserve the selected skill's relative file layout.
3. Use the Skill name as the default repository slug unless the user provides one. Prepare a clean staging directory with SKILL.md at repository root and include the skill's supporting files. Inspect the staged paths and content for credentials, private data, unrelated files, and embedded Git metadata. If a file essential to the Skill contains private material, ask for a publishable replacement. Do not execute scripts from the supplied package merely to inspect it.
4. Verify the signed-in GitHub identity and exact target owner. Use a GitHub connector or authenticated GitHub CLI where available. If the repository already exists, inspect it and reuse it only when it is clearly the destination created for this request. Ask before repurposing an unrelated repository or changing an existing repository's visibility.
5. Commit the staged files to a fresh local Git repository on main. Create the remote with the authorized visibility and push the commit. With GitHub CLI, one option from the staged repository is `gh repo create OWNER/REPO --public --source . --remote origin --push` for an explicitly public request. Match the flag to the requested visibility. If creation or pushing fails, check the remote state before retrying. Reuse a remote created for this request and finish the missing step without force-pushing.
6. Verify the remote owner, repository name, visibility, default branch, and published commit. Check that SKILL.md and its supporting files are present. Return the repository link and actual visibility. If publication is blocked, state what completed and what still needs to happen.

