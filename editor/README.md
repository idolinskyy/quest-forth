# QuestForth Editor (`QuestForthEditor`)

Standalone Qt Widgets app for writing and debugging QuestForth `.forth` scripts.

## Build

```bash
cmake -S .. -B ../build \
  -DCMAKE_PREFIX_PATH="$HOME/Qt/6.x.x/gcc_64" \
  -DCMAKE_BUILD_TYPE=Debug
cmake --build ../build -j --target QuestForthEditor
../build/QuestForthEditor
../build/QuestForthEditor ../quests/warmup/01_lost_badge.forth
```

Needs `Qt6::Widgets` and `questforth_engine`.

## Features

| Feature               | How                                          |
| --------------------- | -------------------------------------------- |
| Line numbers          | Left gutter                                  |
| Breakpoints           | Click the gutter                             |
| Syntax highlight      | Keywords, scenes, strings, numbers, comments |
| Autocomplete          | While typing or **Ctrl+Space**               |
| Word help             | Hover tooltip                                |
| Compile check         | **F7** or toolbar “Check”                    |
| Find / replace        | **Ctrl+F** / **Ctrl+H**                      |
| Debug start           | toolbar “Start” (resets the session)        |
| Step (source line)    | **F10**                                      |
| Continue to BP / wait | **F5** (starts a session when idle)          |
| Answer `CHOICE`       | Double-click in the Choices panel            |
| Stop                  | **Shift+F5**                                 |

Right panels: log, stack, variables, inventory, active choices.

Full language: [`../LANGUAGE.md`](../LANGUAGE.md).
