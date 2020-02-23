# React Testing and Deployment
React has taken the frontend world by storm, and for a good reason. It provides an intuitive model for building data-driven user interfaces. React enables us to write declarative components describing the user interface and provide the data needed to render these interfaces. It then efficiently updates the DOM when this data changes. Redux, on the other hand, enables managing the data that React needs to render interfaces. It offers a predictable way to structure and update the data in frontend applications and pairs quite nicely with React.

Now that we have an idea of how React and Redux work together, we will explore how to go about writing tests for an existing React and Redux application. We will then configure continuous integration with CircleCI, to automate the testing and ensure that any new code we add does not break the existing functionality.

To get the most out of this article, we assume a basic familiarity with React and Redux. If you’re new to React, the Intro to React tutorial provides a good overview of how React works. The Learn Redux section in the Redux docs provides lots of learning resources and the Redux examples page is also a good resource for exploring sample apps and getting a feel for how Redux works.

With this info out of the way, let’s go ahead and get started.
tools to get started with testing:

Jest - Test runner
Enzyme - Testing utility for React
If you check the package.json file, you will notice we already have a test command configured. Let’s start with removing the extra flags given in that command, i.e. --env=node --passWithNoTests, as we are not going to need those going forward.

After removing the flags, the test command should look like this:

"test": "react-scripts test"
react-scripts comes with jest installed and configured, hence we won’t need to install it again.