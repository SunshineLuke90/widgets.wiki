# Code Standardization

Code standards are enforced using ESLint. The ESLint configuration is provided by Esri through Developer Edition, and it's assumed that anyone contributing to the repository is using and following the linter appropriately. Typescript errors are also enforced. 

Pull Requests must pass the linter and typescript checks before they can be merged. This enforces good coding practice, and makes sure that all files are created with consistent formatting, making it easier to collaborate across many users. The linting is done through a GitHub action, in the [linter.yml](https://github.com/SunshineLuke90/widgets/blob/master/.github/workflows/linter.yml) file, which is set to run on pull requests. 

A second version of the linter is run within the deployment workflow, so it's important that the linter is passed before running the publish action, which publishes widgets to NPM, if their package.json has been updated to a newer version than exists on npm currently.