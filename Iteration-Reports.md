### Iteration 1
_May 14 - May 27_

The focus during this initial iteration has been put on working with editor related components and the Monaco Editor dependency. As a result, component tests are now covering all of the editor-related components (located in components/editor) with good test coverage and mutation score results. 

Furthermore, the redundant Monaco Editor dependency previously found in lib/monaco-editor has been removed in favour of the one installed from npm. This has not only made it easier to manage the Monaco Editor dependency in the future, but also decreased the initial application loading time by using Webpack to split up the dependency in different chunks that can be lazy-loaded when needed. How dynamic imports can be used to speed up initial loading times will be further explained in an upcoming Medium article.
 
- **Test coverage**: 30.96% Statements, 23.96% Branches, 25.67% Functions, 31.82% Lines _(from: 22.9% Statements, 13.61% Branches, 13.9% Functions, 23.63% Lines)_
- **Mutation score** (higher is better): 10.49%, 523/5061 _(from: 4.77%, 230/4902)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-1)


### Iteration 2
_May 28 - Jun 10_

During iteration 2, tests have been added to cover the application store and all corresponding actions in the Flux architecture. This helps verifying that important key-functionality keeps working as expected as the application evolves. 

The use of forceUpdate has been removed from several components in favor of using the normal React lifecycle methods and reading from state/props. These changes has been verified by adding tests that cover the changed components and their corresponding utilities.

Worth mentioning is also the addition of the assertion library jest-enzyme. This adds a bunch of useful assertions to project which makes the tests easier to read and helps produce better error messages when tests fail. The benefits of jest-enzyme will be further explained in an upcoming Medium article.


- **Test coverage**: 43.52% Statements, 34.17% Branches, 38.57% Functions, 44.78% Lines _(from: 30.96% Statements, 23.96% Branches, 25.67% Functions, 31.82% Lines)_
- **Mutation score** (higher is better): 18.00%, 914/5138 _(from: 10.49%, 523/5061)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-2)

### Iteration 3
_Jun 11 - Jun 24_   

First of all, the project has now passed the first evaluation and is on track with the laid out roadmap. The goal is to finish testing all of the component during the next iteration.

During iteration 3, unit tests have been added to cover all of the model classes as well as some associated utility functions. Each model has also been extracted into its own file to make it easier to navigate the models and to measure the coverage and mutation score of each class.

Tests have also been added for the Problems and DirectoryTree components. These components have previously contained some nested classes which have now been broken out to simplify the testing process. As a bonus, this also means that some functionality now can be shared between components.

Furthermore, be able to catch and log errors originating in the front end - Sentry and the new (since React 16) concept of Error Boundaries have been introduced into the project. This setup has already catched a few errors and will be evaluated further during the next iteration. 

- **Test coverage**: 57.74% Statements, 57.19% Branches, 50.14% Functions, 59.47% Lines _(from: 43.52% Statements, 34.17% Branches, 38.57% Functions, 44.78% Lines)_
- **Mutation score** (higher is better): 36.70%, 1886/5174 _(from: 18.00%, 914/5138)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-3)

### Iteration 4
_Jun 25 - Jul 8_   

During iteration 4, the focus has been put on finishing up with component testing. As planned, tests are now covering all of the components which means that backlog item 01 can be considered done. A majority of the time have been spent on writing tests for the App component using a combination of Enzyme rendering and Snapshot testing.

Furthermore, tests have also been added for all compiler services related files. The original plan was to start testing Services during the next iteration but due to some planned time off this task was started a head of schedule.

Worth mentioning are also two small fixes that improves the development environment/code quality in the project. First of all, linting has now been enabled for the /tests folder as well, making it easier for contributors to be consistent in their code style when writing tests. Secondly, the line mapping in the coverage reports have been fixed to correctly map back to the original TypeScript files. This makes it easier to detect which lines that are uncovered and have also corrected coverage measurements for a bunch of files.  

- **Test coverage**: 75.66% Statements, 74.48% Branches, 75.63% Functions, 75.64% Lines 2509/3317 _(from: 57.74% Statements, 57.19% Branches, 50.14% Functions, 59.47% Lines)_
- **Mutation score** (higher is better): 50.34%, 2621/5232 _(from: 36.70%, 1886/5174)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-4)

### Iteration 5
_Jul 9 - Jul 22_   

The first week of iteration 5 contained some planned time off as discussed with my mentor. The last week was mostly spent of writing tests for the services (contained in service.ts) resulting in a big overall coverage improvement (+10%). Tests where also added for all language definition files as well as some utilities.

Furthermore, PR #342 provides a rework of two PRs from iteration 4 that reverted / not merged due to some breaking functionality. It fixes file/directory upload via regular input and the handling of name collisions when moving/uploading files (but not when building/assembling/disassembling etc).

Coverage has now reached acceptable levels meaning that the most important task during the final iteration is to publish some results and thoughts about this project. 

- **Test coverage**: 89.03% Statements, 85.71% Branches, 86.84% Functions, 89.24% Lines _(from: 75.66% Statements, 74.48% Branches, 75.63% Functions, 75.64% Lines 2509/3317)_
- **Mutation score** (higher is better):  _(from: 50.34%, 2621/5232)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-5)