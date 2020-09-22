At AdoptOpenJDK we want to help people to get into OpenSource, Java and the Java Community. Therefore it is quite important for us to provide help to people that want to start working on open source.

AdoptOpenJDK provides several issues that are labeled as **`good first issue`**. All this issues are perfect to start working on an open source project. The issues provide user friendly descriptions and a lot or helpful links to documentations and tutorials to directly start working on such issue. Even if you are not really familiar with GitHub in general the issues link to user friendly tutorials that will help users to understand the workflows of forks and pull requests.

An example of a **`good first issue`** as it is defined today can be found [here](https://github.com/AdoptOpenJDK/IcedTea-Web/issues/706).

You can find a list of all issues that are labeled by **`good first issue`** [here](https://github.com/issues?q=org%3AAdoptOpenJDK+label%3A%22good+first+issue%22).

# Templates

We are currently working on an issue template for issues that are labeled as a **`good first issue`**. You can find the current version of the template [here](https://gist.github.com/hendrikebbers/8e4dec9ddea5e2a420080d1314af025f). Next to this we plan to add a section about "First timers support" to each contributing.md file in all repositories. The current state of the section can be found [here](https://gist.github.com/hendrikebbers/0f9cdd18076343b3bbe5f2d162733b6e).

# Workflow to create good first issues

Whenever you assume that an issue could be a **`good first issue`** you should label it with the **`good first issue - candidate`** label. By doing so it can be reviewed and modified to become a **`good first issue`**.

You can find a list of all issues that are labeled by **`good first issue - candidate`** [here](https://github.com/issues?q=org%3AAdoptOpenJDK+label%3A%22good+first+issue+-+candidate%22).

All issues that are labeled as **`good first issue - candidate`** should be reviewed and maybe refactored to become **`good first issue`** labeled issues. Here the following rules should be applied:

- The title of the issue must specify the problem
- The description of the issue must be based on our [issue template](https://gist.github.com/hendrikebbers/0f9cdd18076343b3bbe5f2d162733b6e)
- The issue should not contain any comments. Comments make it already harder to understand for a newbie. All relevant information that are in the comments should be added to the description of the issue. The comments should be removed afterwards. If this is not possible the best solution is to create a new issue for the **`good first issue`**, link it to the original one, and close the original one.
- When defining the description of the issue it always makes sense to link to documentations or helpful files (maybe even directly to the code) to help a newcomer to find the right starting point to work on the issue

Once the issue is refactored and reviewed it should be labeled as **`good first issue`** and the **`good first issue - candidate`** label should be removed. Next to this we should label all this issues with **`help wanted`** and **`Hacktoberfest`**.



