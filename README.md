Demonstration of a bug that causes Angular Language Service 21.2.4 to no longer find the TypeScript version specified by the Visual Studio Code setting js/ts.tsdk.path when it is a relative path in the workspace.

Repository setup:
- Used Angular CLI to generate a boilerplate application
- Ran `yarn dlx @yarnpkg/sdks vscode` to generate .yarn\sdks\typescript, which is where the custom TypeScript version is located

Reproduction steps:
- Install Yarn (if you haven't already)
- Run `yarn` to install packages
- Install the ZipFS extension
- Install the Angular Language Service extension version 21.2.4
- When prompted, allow Visual Studio Code and the Angular Language Service to use the workspace's TypeScript version (5.7.3-sdk)
- Open the Output window and select Angular Language Service from the dropdown
- Open src/app/app.component.html
- Observe in the Output window that the Angular Language Service loads TypeScript version 5.9.3 instead of the workspace's TypeScript version
- Subsequent errors in the Output window are caused by the workspace's TypeScript version not being used

If you change the Angular Language Service extension to version 21.2.3, it correctly loads the workspace's TypeScript version.
