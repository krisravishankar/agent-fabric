---
name: pull-all
description: >
  Pull latest from all git repositories in the current workspace.
  Optionally checks out a specified branch before pulling.
  If no branch is specified, pulls on whichever branch is currently checked out.
---
# Pull All Repos
Pull latest changes from all git repositories under the current working directory.
## Behavior
1. **Determine the workspace root** — use the current working directory (cwd) as the root. Do NOT hardcode any path.
2. **Ask for a branch name** — prompt the user: "Which branch should I check out before pulling? Leave blank to pull on each repo's current branch."
3. **Enumerate repos** — find all immediate child directories under the workspace root that contain a `.git` folder.
4. **For each repo:**
   - If the user requested discarding local changes, run `git checkout .` and `git clean -fd` first.
   - If a branch was specified, attempt `git checkout <branch>`. If the branch doesn't exist in that repo, skip checkout and stay on the current branch.
   - Run `git pull` and capture the result.
5. **Report a summary** — show a table with repo name, branch, and result (updated / already up to date / error).
## Implementation
Run this PowerShell script, substituting `$root` with the cwd and `$targetBranch` with the user's input (or `$null` if they want current branches):
```powershell
$root = Get-Location  # always use current working directory
$targetBranch = $null  # set to branch name if user provided one
$discardChanges = $false  # set to $true if user wants to discard local changes
$repos = Get-ChildItem -Path $root -Directory | Where-Object { Test-Path (Join-Path $_.FullName ".git") } | Sort-Object Name
$results = @()
foreach ($repo in $repos) {
    $dir = $repo.FullName
    $name = $repo.Name
    if ($discardChanges) {
        git -C $dir checkout . 2>$null
        git -C $dir clean -fd 2>$null
    }
    if ($targetBranch) {
        $checkoutResult = git -C $dir checkout $targetBranch 2>&1
        if ($LASTEXITCODE -ne 0) {
            # Branch doesn't exist in this repo — stay on current branch
        }
    }
    $branch = git -C $dir rev-parse --abbrev-ref HEAD 2>$null
    $pullResult = git -C $dir pull 2>&1
    $pullExit = $LASTEXITCODE
    $status = if ($pullExit -ne 0) {
        $errMsg = ($pullResult | Out-String).Trim()
        if ($errMsg.Length -gt 100) { $errMsg = $errMsg.Substring(0, 100) + "..." }
        "ERROR: $errMsg"
    } elseif ($pullResult -match "Already up to date") {
        "Up to date"
    } else {
        "Updated"
    }
    $results += [PSCustomObject]@{
        Repo   = $name
        Branch = $branch
        Status = $status
    }
}
$results | Format-Table -AutoSize
```
## Notes
- The workspace root is always the agent's current working directory — never hardcode a path.
- If `git pull` fails (e.g., local changes conflict), report the error but continue with the remaining repos.
- Always show all repos in the summary, even if they were skipped or errored.
- Use `ask_user` to prompt for the branch name before starting (unless the user already specified one).
