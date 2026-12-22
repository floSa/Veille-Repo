# kawre/leetcode.nvim

> **Neovim extension** for solving LeetCode problems without leaving the editor.

## The problem
Switching between browser and editor breaks concentration during algorithm practice.

## What it actually does
Dashboard, formatted problem statements, daily or random problem.
Runs and submits code from Neovim, with a problem cache.
Handles about twenty languages, including Python3 and SQL not cited.

## How it is wired
```mermaid
flowchart TD
  LL["lua/leetcode.lua"] --> CM["command/init.lua"]
  CM --> PA["page/menu.lua"]
  PA --> PK["picker"]
  PK --> QU["question.lua"]
  QU --> CN["console/init.lua"]
  CN --> RN["runner/init.lua"]
  RN --> QS["api/question.lua"]
```

## Trying it
Installation through lazy.nvim with `"kawre/leetcode.nvim"`, then:
```bash
nvim leetcode.nvim
```

## Cost and gotchas
Neovim 0.9 or later, plenary, nui and a picker. Sign-in is done by copying the session cookie, which may expire during periods of heavy load.

## What it is not
Not announced as an official LeetCode product.
No offline execution: the code goes through their API.

## Alternatives
Leetbuddy.nvim: cited in the credits as a neighbouring project.

## For you
Skip for work: personal interview training, only useful if you use Neovim.
