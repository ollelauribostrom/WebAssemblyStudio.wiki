Backlog items
-------------
| ID | Task                | Files                                             | Status |
| -- | ------------------- | ------------------------------------------------- | ------ |
| 01 | Component tests     | src/components/*                                  | doing   |
| 02 | Unit test: models   | src/model.ts                                      | doing   |
| 03 | Unit test: actions  | src/actions/*, src/dispatcher.ts                  | done   |
| 04 | Unit test: stores   | src/stores/*                                      | done   |
| 05 | Unit test: services | src/service.ts, src/worker.ts, src/message.ts     | todo   |
| 06 | Unit test: utils    | src/languages/*, src/utils/*, src/utils.ts, src/monaco-extra.ts, src/monaco-utils.ts, src/gulpy.ts, src/index.tsx, src/config.ts, src/errors.ts            | todo   |
| 07 | Phase 1 evaluation  | -                                                 | doing   |
| 08 | Phase 2 evaluation  | -                                                 | todo   |
| 09 | Final evaluation    | -                                                 | todo   |

Test coverage as acceptance criteria
------------------------------------
The goal of this project is not to reach 100% test coverage - but rather to ensure that the WebAssembly Studio project contains a high quality test suite that is able to detect bugs and breaking changes. As discussed by [Martin Fowler](https://martinfowler.com/bliki/TestCoverage.html), using a specified level of test coverage as a target (or in this case an acceptance criteria) might lead to lower quality tests with the sole purpose of reaching that level. Test coverage is useful for finding untested parts of your code, but it does not say much about the quality of your tests. With that said, coverage will naturally increase and is expected to be within the range of 85-95% at the end of this project. 

Acceptance criteria for all testing tasks
-----------------------------------------
- The tests are easy to understand
- The tests are covering all crucial scenarios/paths in the specified files (Coverage is measured)
- The tests are fast (Mocks are used to replace async functionality)
- The tests are effective in catching bugs (Mutation testing have been performed to ensure a low level of surviving mutants)



