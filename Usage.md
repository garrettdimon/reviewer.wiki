Reviewer can be added to your workflow in several ways depending on how your development and release process work. Frequently, you might use it in different ways for each context.

Ultimately, it all boils down to the command line, and the other contexts are simply examples of how the command-line could be used in each context.

One of the major benefits of using Reviewer is that you can be confident that it will run your commands with the same settings across different contexts. So if you've got a highly-customized Rubocop setup, you won't have to keep track of the configuration options everywhere you run it.

- Command Line
- Guard
- Git Hooks
- Pull Requests
- Continuous Integration
- Releases/Deploys

## Command Line

The base command will run all all analysis tools but won't run anything that makes changes to yor code:

`review`

You can use the `--format` flag to have it only run the formatters:

`review --format`

If you've configured tags for the various tools, you can use tags to run a subset of tools:

`review --tags ruby`

Or you can focus on a specific set of files:

`review --targets ./app`

And there's a few magic keywords for only running against special groups of files:

`review --targets staged` - Only run the tools against the staged files in order to save time.

Or if you just want to run that one tool, you can use the key for the command from your YAML configuration file:

`review rubocop`

## Guard

Just like with testing, you may want to run some subset of your reviewers via Guard to help you stay on top of tiny details so you're not overwhelmed when you run a full review.

Or, you may want to run your dependency audits before Guard starts up so that you don't end up sifting through test failures only to find out they're all caused by a single dependency.

## Git Hooks

[Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) are a great way to automate running some tests prior to committing.

You could tag a set of commands as 'pre-commit' and run `review --tags pre-commit --targets staged`

## Pull Requests

Since commits are more frequent, they may be focused on the lighter and faster tools, but for a pull request, you may be more comfortable running some of the longer-running checks.

You could tag a set of commands as 'pr' and run `review --tags pr`

## Continuous Integration

For continuous integration, you may only want to run the absolutely critical checks that should stop a release.

So you might tag commands with `pr` and run `review --tags ci`

## Releases/Deploys

Depending on how you deploy, you may want some final smoke tests just to be sure.

A tag like `critical` could be used on everything that will cause the app to break if it's released without addressing the issues, and then `review --tags critical` could be a part of your workflow.