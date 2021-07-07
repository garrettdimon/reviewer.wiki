*Reviewer reduces the friction of using multiple automated code review tools so you can use them more frequently and consistently.*

Reviewer is *not* a tool for automating or scripting work. Essentially, if you use tools that scan your code and provide a result, grade, or output to help you improve that code, then Reviewer can help make it easier to use those tools together.

# How does it work?
Reviewer acts as wrapper around your code-review-based tools and helps you:

- Use code review tools more frequently and consistently with shorter and easier-to-remember commands and options.
- Type less by using a shorter command that handles how to run all of your configured tools.
- Reduce the need to remember the syntax and options for different commands.
- Streamline setup of code review tools for new team members or new machines.
- Separate code review tools from your project repositories so they can more easily be standardized across an organization and aren't inconsistently applied and updated across multiple repositories.
- Use more code review tools without worrying about them becoming collectively cumbersome or imposing because you can enable or disable individual tools any time.
- Run different sets of tools in different contexts. You can configure dozens of tools, run six of them in development, two in continuous integration, all of them before a pull request, or just a single tool on-demand. Or none at all.
- Keep an eye on individual and collective tool performance so you're able to make more informed decisions about which tools to run in which context.
- More easily run tools on subsets of files without needing to remember the flags and syntax for specifying files for each command.
- Improve code faster by silencing all output when a tool returns a passing score and only showing the output when a tool fails or you explicitly request to see it.

# A Quick Preview
An example is the easiest place to start. If your project has a handful of commands for reviewing/formatting/testing your code, you could run each command individually, maybe write a shell script, or just use reviewer.

```shell
# Say you have a handful of commands you'd like to run regularly...
yarn audit --level moderate
bundle exec bundle-audit check --no-update
bundle exec rubocop --parallel
bundle exec erblint --lint-all --enable-all-linters
yarn stylelint .
yarn eslint .
bundle exec rake notes

# Or with reviewer...
rvw
```

There's some configuration involved to get there, but Reviewer aims to keep it relatively simple, and, most importantly, aims to ensure that the up-front investment in configuration pays for itself time and again.

## What is Reviewer and what does it do?

We have access to so many great tools to help us write better code with less effort. Linters. Formatters. Static analysis. Dependency audits. Automated tests. Test coverage. Documentation generators. Documentation coverage. Code smells. And so much more.

However, every command has a variety of options and its own unique dialect. It's difficult to remember which commands to run when or what options to pass to those commands. Moreover, the tools can be overwhelming the first time they're run on a project.

Use a few of them, and the drawbacks start to outweigh the benefits. And don't even think about trying to add them to a legacy project--analysis tools will flood your screen with more complaints than any reasonable person can handle.

The added friction is just enough to avoid using them. Or, if they are used, they might not be run consistently with the correct options by everyone on the team or across the various contexts you might want them to run.

Reviewer wraps these diverse tools to provide a more unified and less overwhelming approach for automated tooling for both new and old projects.

## How does Reviewer help? Why not use the tools directly?

Reviewer is one of those tools where the benefits are difficult to appreciate until you're using it regularly. But let's look at an overly-simplified hypothetical project before and after using Reviewer.

Before setting up Reviewer, a team may have a variety of commands that are run infrequently or inconsistently. Some of those commands run in CI. Some are run by developers at the command-line. And some might be run on pull requests. Moreover, if you wanted to run all of them, the output is overwhelming--even when they don't find issues.

And some of those commands have options to auto-correct issues. So to benefit from that, you have to remember whether the flag is `--write`, `--fix`, `--auto-correct`, or something else. And that's just the flags for auto-correcting.

And, if you just want to review certain files, you would need to know the right syntax to pass the collection of files to each command in the format it needs, and then you have to type out the path for those files for each command.

And it's smart too. When a command fails, it stops and shows you just that one problem. Since commands are defined in order, it won't waste your time trying to run later commands if the earlier critical commands fail.

We already looked at the most basic example above, so let's look at some of the convenience Reviewer brings.

You can run all of Reviewer, but sometimes you just want a specific subset of commands.

```
# Audit your dependencies with...
yarn audit --level moderate
bundle exec bundle-audit check --no-update

# Or, assuming they're tagged as `dependencies` in your configuration...
rvw --tags dependencies

# Or, assuming Reviewer doesn't find any tools or keywords matching `dependencies`...
rvw dependencies
```

Or when you want to use the formatter options...

```
# You could remember each of these commands...
bundle exec rubocop --auto-correct
bundle exec erblint --lint-all --enable-all-linters --autocorrect
yarn stylelint --fix .
yarn eslint --fix .

# Or with reviewer, you could run...
fmt

# Or maybe just the formatters for the front-end code...
fmt --tags frontend

# Or, assuming Reviewer doesn't find any tools or keywords matching `frontend`...
fmt frontend
```

Or you could even focus on a subset of files across all of the commands...

```
# Type a bunch repeatedly or copy and paste...
flog ./app/models/**/*.rb
flay ./app/models/**/*.rb
reek ./app/models/**/*.rb
rubocop ./app/models/**/*.rb

# Or tell Reviewer to focus on a certain file type...
rvw --files rb

# Or use one of the magic keywords...
rvw staged
```

To put it all together, you could run `review --tags ci` during continuous integration and `review --tags precommit --files staged` in a pre-commit hook. And you can be confident it will run the way you've configured it with the same options everywhere.

Or, while you're developing, you could frequently run reek, flay, and flog against a single file with. `review --tags quality --files ./app/model/user.rb`

Reviewer strives to remove the friction of using these great tools and makes it easier to remember the commands, faster to type them, more consistent to use across contexts, and faster to execute by making it easier to run on fewer files.

## Sounds great. What's the catch?

There's no catch per se, but like any tool that serves as an interface to other tools, you have to add yet another thing to your stack, and that thing requires some up-front configuration to get it dialed in. That said, Reviewer strives to mitigate these downsides in a few different ways:

1. Reduce configuration through pre-built "recipes" for popular tools. Anyone can contribute to these. For better or worse, it's just YAML.
2. Expose the underlying commands it's running. In order to reduce obfusation and make debugging easier, Reviewer shows the exact commands as it runs them. This can help you catch errors or copy and paste a command to run it independently.
3. Stay simple and get out of the way. While there's a lot going on under-the-hood, Reviewer's whole purpose is to make day-to-day usage of analysis tools easier. It knows it's place and does its best to stay out of the way.
4. Streamline setup. What Reviewer lacks in initial configuration speed, it makes up for in future installation speed. In addition to declaring the commands and options for running a given tool, Reviewer supports configuring an installation command and providing a link to installation instructions. So if a specific tool isn't installed via dependency declarations, Review will either proactively prompt you to install it or provide a link to more in-depth installation instructions.

## Philosophy & Priorities

- **Serve as a frictionless wrapper.** Reviewer's only job is to unify a collection of disparate commands so they're easier to use with higher frequency and less friction.
- **One thing at a time.** You want to run multiple tools, but running several different tools manually is tedious. And scripting them all together is noisy. Reviewer runs each tool independently, and if one fails, it stops so you can focus on that issue without being distracted by cascading issues.
- **Fast enables frequent.** Everything in Reviewer has to be done with an eye towards speed. If a process takes an hour to complete, it can't be run frequently. At ten minutes a team might tolerate it in their continuous integration pipeline. But for a developer to run something frequently and catch problems sooner rather than later, it needs to run in seconds.
- **Nudge. Don't judge.** While individual tools may provide an overall score, grade, or report, Reviewer strives to focus on opportunities and enabling regular small improvements rather than emphasizing just how many issues there are across the whole project.
- **Suppress noise.** There's only so much information a person can process. If you run five different analysis tools together, it's painful to scroll back through the output to find issues. Reviewer tries to follow the Unix philosophy. Silence is success. You only see the output from a tool when there's a problem, and when there _is_ a problem, it stops right there.
- **Progress. Not perfection.** Using analysis tools can be overwhelming. Using multiple can be downright depressing--especially if you're trying to clean up a legacy project. Reviewer strives to give you convenient ways to only focus on improving a little at a time by making it easier to run different tools at different times so a minor linting issue doesn't block you from releasing a hot fix.
- **Simple but tunable.** Reviewer should work out of the box, but each analysis tool has limitless options. So it's important that teams can tune the options to meet their needs.
- **Bend. Don't break.** With countless tools run in a variety of approaches, Review strives to accommodate all approaches. So whether you're working with a shell script, Rake, Bundler, Yarn, or something else, you can have a unified approach to running the commands.
- **Consider context.** A front-end developer may only want to run the tools related to the code they're writing. You may want to run dependency audits when you start the test suite, but you don't want to run them every time you write new code. And you certainly won't tolerate a linter blocking a critical release over a harmless spacing issue. Reviewer strives to make it easier to run different tools in different contexts.
- **Different tools. Different severities.** When you're running multiple analysis tools, some are more important than others. Failing tests are more important than failing linters, and your tests are failing, fixing linting issues isn't important. Reviewer runs your tools in order, and when an earlier tool fails, it stops in its tracks and lets you know.
