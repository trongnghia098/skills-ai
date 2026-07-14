# Skill Workflow Routing

When orchestrating multi-step tasks, consider these workflow sequences. Skills are listed in typical execution order.

## Core Development Workflow

```
/vit:plan → /vit:cook → /vit:test → /vit:code-review → /vit:ship → /vit:journal
```

| User Intent | Suggested Start |
|-------------|----------------|
| "implement feature X", "build X", "add X" | `/vit:plan` then `/vit:cook` |
| "execute this plan" | `/vit:cook <plan-path>` |
| "quick implementation" | `/vit:cook --fast` |

## Bugfix Workflow

```
/vit:scout → /vit:debug → /vit:fix → /vit:test → /vit:code-review
```

| User Intent | Suggested Start |
|-------------|----------------|
| "X is broken", "error in X", "bug in X" | `/vit:fix` (auto-scouts internally) |
| "CI is failing", "tests broken" | `/vit:fix --auto` |
| "investigate why X happens" | `/vit:scout` then `/vit:debug` |

## Investigation Workflow

```
/vit:scout → /vit:debug → /vit:brainstorm → /vit:plan
```

| User Intent | Suggested Start |
|-------------|----------------|
| "understand how X works" | `/vit:scout` |
| "why is X happening" | `/vit:debug` |
| "explore options for X" | `/vit:brainstorm` then `/vit:plan` |

## Post-Implementation Checklist

After completing implementation work, consider:
- `/vit:code-review` — review changes before merging
- `/vit:ship` — run full shipping pipeline (tests, review, version, PR)
- `/vit:journal` — document decisions and lessons learned

## Setup Skills

Before starting implementation in a shared codebase:
- `/vit:worktree` — create isolated worktree for the feature/fix
- `/vit:scout` — discover relevant files and code patterns
