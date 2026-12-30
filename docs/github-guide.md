# Git CLI team workflow

**Source** - The project decision is one private repository, task branches and reviewed pull requests; see [decisions](../decisions.md). **Reasoned** - The steps below apply that workflow to this standalone starter folder. Commands are instructions, not execution records.

## Project manager: publish manually

Open PowerShell in `C:/brain/projects/VOIDer/project`.

```powershell
git init -b main
git rev-parse --show-toplevel
```

Continue only if the reported Git root is this `project` folder. Configure your Git author name/email if needed. Review the files before committing:

```powershell
git status --short
git add .
git diff --cached --stat
git diff --cached
git commit -m "Add VOIDer project structure and team plan"
```

Create an empty **private** repository on GitHub, without adding another README, license or gitignore. Replace OWNER in the URL below:

```powershell
git remote add origin https://github.com/OWNER/voider.git
git push -u origin main
```

Confirm the Private badge. Invite the three teammates through Settings > Collaborators > Add people. They accept invitations using their own accounts. Create one GitHub issue per file in `docs/week-1-issues/`, assigning each to its member. Create a private project board if useful: To do, In progress, In review, Done. Track deadlines and blockers on the issues.

## Each member: clone once

```powershell
git clone https://github.com/OWNER/voider.git
cd voider
```

## Each task: branch, commit, push, review

Start with a clean working tree; finish current work before switching tasks.

```powershell
git status
git switch main
git pull --ff-only origin main
git switch -c docs/equipment-requirements
```

Edit the assigned files. Stage only the files for the task, review the staged diff, then commit and push. Example for Member 02, after creating both files:

```powershell
git add docs/requirements/campus-and-equipment.md docs/team/member-02.md
git diff --cached
git commit -m "Document campus and equipment requirements"
git push -u origin docs/equipment-requirements
```

Open a pull request on GitHub with `main` as the base. Include the issue number, what changed, actual checks and any blockers. Request a teammate review. M01 merges after review; another member reviews M01's own PRs. Push corrections to the same branch. After merging, switch to `main` and pull before creating the next task branch.

Branch examples: `docs/equipment-requirements`, `feat/volunteer-registration`, `fix/vote-expiry`. Use one branch per task. Follow PR review for changes to `main`. Where the account plan supports private-repository branch protection, require PRs and one approval; otherwise follow the same rule as a team agreement.

Use [the four-week plan](four-week-plan.md) for assignments. Each member's practice PR adds their own file under `docs/team/`. Update [the Scrum log](scrum-log.md) with links, actual progress and blockers. Mark tasks complete after review, relevant verification and merging.
