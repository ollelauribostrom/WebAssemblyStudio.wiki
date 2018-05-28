### Iteration 1
_May 14 - May 27_

The focus during this initial iteration has been put on working with editor related components and the Monaco Editor dependency. As a result, component tests are now covering all of the editor-related components (located in components/editor) with good test coverage and mutation score results. Furthermore, the redundant Monaco Editor dependency previously found in lib/monaco-editor has been removed in favour of the one installed from npm. This has not only made it easier to manage the Monaco Editor dependency in the future, but also decreased the initial application loading time by using Webpack to split up the dependency in different chunks that can be lazy-loaded when needed.
 
- Overall test coverage increased to: 30.96% Statements, 23.96% Branches, 25.67% Functions, 31.82% Lines (from: 22.9% Statements, 13.61% Branches, 13.9% Functions, 23.63% Lines)_
- Overall mutation score (higher is better): 10.49%, 523/5061 _(from: 4.77%, 230/4902)_

A list of deliverables is found [here](https://github.com/ollelauribostrom/WebAssemblyStudio/wiki/Deliverables#iteration-1)