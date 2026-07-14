# Skill Workflow Routing

When orchestrating multi-step tasks, consider these workflow sequences. Skills are listed in typical execution order.

## Core Development Workflow

```
/vit:plan → /vit:cook → /vit:test → /vit:code-review → /vit:ship → /vit:journal
```

| User Intent | Suggested Start |
|-------------|----------------|
| "implement feature X", "build X", "add X" | `` then `` |
| "execute this plan" | ` <plan-path>` |
| "quick implementation" | ` --fast` |

## Bugfix Workflow

```
/vit:scout → /vit:debug → /vit:fix → /vit:test → /vit:code-review
```

| User Intent | Suggested Start |
|-------------|----------------|
| "X is broken", "error in X", "bug in X" | `` (auto-scouts internally) |
| "CI is failing", "tests broken" | ` --auto` |
| "investigate why X happens" | `` then `` |

## Investigation Workflow

```
/vit:scout → /vit:debug → /vit:brainstorm → /vit:plan
```

| User Intent | Suggested Start |
|-------------|----------------|
| "understand how X works" | `` |
| "why is X happening" | `` |
| "explore options for X" | `` then `` |

## Post-Implementation Checklist

After completing implementation work, consider:
- `` — review changes before merging
- `` — run full shipping pipeline (tests, review, version, PR)
- `` — document decisions and lessons learned

## Setup Skills

Before starting implementation in a shared codebase:
- `` — create isolated worktree for the feature/fix
- `` — discover relevant files and code patterns