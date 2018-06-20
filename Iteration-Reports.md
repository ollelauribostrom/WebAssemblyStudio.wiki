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
_todo_

- **Test coverage**:  _(from: 43.52% Statements, 34.17% Branches, 38.57% Functions, 44.78% Lines)_
- **Mutation score** (higher is better):  _(from: 18.00%, 914/5138)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-3)