Reviewer's uses YAML for configuration. You can set up the configuration yourself or pull from pre-built [recipes for popular code review tools](https://github.com/garrettdimon/reviewer/wiki/Recipes).

The YAML serves as a structured way to unify the options for running each tool. It also provides opportunities for adding additional meta data like name, description, and links to help with a variety of house-keeping related to the tools.

Here's a quick example to show the big picture before diving into each configuration option individually.

```yaml
<tool-key>:
  disabled: false
  name: Tool
  description: A tool that finds issues and fixes code.
  tags: [syntax, security]
  links:
    home: https://example.com
    install: https://example.com/install
    ignore_syntax: https://example.com/ignore
  commands:
    install: 'bundle install tool'
    prepare: 'bundle exec tool update'
    review: 'bundle exec tool'
    format: 'bundle exec tool --format'
    quiet_option: '--quiet'
    max_exit_status: 1
   env:
     report: false
   flags:
     format: json
```

The only truly required configuration option is the `review` command entry. So if you want to try out a new tool without investing too much time in the initial configuration, you could use something as simple as the following and then fill in the other values if you decide to use it long-term.

```yaml
tool-name-key:
  commands:
    review: 'bundle exec tool'
```

# The Options

## YAML Key
`<tool-key>` serves as a shortcut to run a specific tool. So if you have dozens of tools configured, you may not want to wait for all of them to run and may only want the one you're focused on. So if you have an entry named `tests`, you could run `rvw tests`, and it will only run that tool.

## Disabled - Boolean
If there isn't an entry for `disabled`, a tool is assumed to be enabled. So `disabled: false` would do the same as excluding the key entirely. `disabled: true` means that tool will be skipped when running multiple tools.

When a tool is disabled, you can still run it individually by specifiying it. So if you run `rvw <tool-key>`, that tool will be run even if it is disabled. This makes it easier to configure a tool that you occasionally want easy access to but otherwise don't want to run regularly.

## Name & Description - Strings
These are primarily used for readable output when the tools are run. By default, Reviewer suppresses the output for tools and instead shows only their name, description, and how long the command took to run.

These are most helpful when used to serve as reminders or explanations of a tool's purpose and provide flexibility. For example, if you're using [Rubocop](https://rubocop.org), you could just as easily use the name 'Rubocop' as 'Ruby Syntax'. It's purely descriptive and doesn't affect behavior.

And you can optionally use the `description` to expand on what it does. With only a couple of tools, you may not find it all that helpful, but once you have a suite of tools, the description can come in really handy when different team members add new tools.

```shell
Rubocop · Review Ruby Syntax
Success (1.586s)
```

## Tags - Array of Strings
The Tags entry enables one of the core features of Reviewer by letting you easily run different subsets or combinations of tools. For example, if you only want to run specific tools in your continuous integration, you could tag those tools with 'ci' and run `rvw ci` (or `rvw -t ci` or `rvw --tags ci`).

There's incredible flexibility with tags. You could use them to identify the types of files that tool scans: ruby, css, html, javascript, js, erb, yaml, etc. Or you could use them based on teams and responsibilities: frontend, backend, ops, etc. Or you could use purpose-based tags: security, syntax, docs, etc. Context-based tags can come in handy as well: ci, pr, release, etc. And sometimes, speed-based tags could come in handy: fast, slow, turtle, rabbit, etc.

## Links
TODO

## Commands
TODO

## Env
TODO

## Flags
TODO
