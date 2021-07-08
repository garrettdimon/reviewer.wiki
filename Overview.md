# What is Reviewer and what does it do?

*Reviewer reduces the friction of using multiple automated code review tools so you can use them more frequently and consistently.*

Reviewer is *not* a tool for automating or scripting work. Essentially, if you use tools that scan your code and provide a result, grade, or output to help you improve that code, then Reviewer can help make it easier to use those tools together.

# How does Reviewer help?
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

# Why use Reviewer?
If it's not immediately clear how Reviewer can help, you're in the right place. So if you're curious but not sure if it's worth your time, you're in the right place. Depending on your familiarity or experience with code review tools, it maybe worth addressing the value of those tools before we talk about Reviewer.

## Why use automated code review tools?
If you're already familiar with and sold on automated code review tools, then you can skip down to the next section. If not, let's talk in broad strokes about the benefits of using them.

When writing software, [the sooner you catch (and fix) problems, the cheaper it is.](https://sifterapp.com/academy/overview/quality/) In fact, this holds so true, that one could argue increasing the quality of code is effectively free. (To a point of course.)

And there's a plethora of modern automated tools that can facilitate catching problems incredibly early in the development process in a very efficient manner. And the vast majority of these tools are open source and readily available. And for the most part, they're reasonably straightforward to use.

So instead of trudging through your code for every bug, you let the machines proactively keep an eye on your code so they can alert you to issues sooner. For many types of problems, not only are the machines faster at finding problems, but they're more accurate as well. You save time and money, and the quality of your software increases.

In some cases, the automated tools can not only find issues but also automatically correct some classes of issues without any effort on your part. Again, you save time and money while your software quality improves.

The only drawback is that the tools take a little time to setup, some effort to keep them current, and they can occasionally be a little cumbersome or over-bearing in the wrong contexts.

That's where Reviewer comes in.

## Why add Reviewer to the mix?
With so many truly great tools to help improve your codebase, it's a shame not to make the most of them. Unfortunately, with so many different tools it's tough to remember all of the right parameters and options for each. And even if you can remember every single option for every tool, it's a lot of typing. And more typing not only means more time but more risk of typos.

Reviewer changes the equation a bit and provides a streamlned approach to managing and running all of these amazing tools so you don't have to have a perfect memory or type a dozen commands every time you want the computer to review your code.

Reviewer strives to make it easier and more natural to put all of these great tools to work together in a way that scales even if you have a dozen tools to run against your codebase, and even if you run some tools in one context and other tools in another context.

They'll consistently apply their correct configurations and make it friction-less to keep your code in tip-top shape. But enough hype, let's talk examples.

What if, instead of...

```shell
> yarn audit --level moderate
> bundle exec bundle-audit check --no-update
> bundle exec rubocop --parallel
> bundle exec erblint --lint-all --enable-all-linters
> yarn stylelint .
> yarn eslint .
```

...you could just type...

```shell
> rvw
```

And what if when it ran all of your desired tools, instead of flooding the screen with output when it's successful, it showed concise and readable output without any "noise" unless the tool fails.

And what if it also told you how long each tool takes to execute in case you only want to run the slow tools in specific contexts?

```shell
Bundler Audit · Review Gem Dependencies for Security Issues
Success (2.064s)

Minitest · Unit Tests
Success (1.339s)

Rubocop · Review Ruby Syntax & Formatting for Consistency
Success (2.841s)
```

But when the tool finds a problem, what if it knew not to run any subsequent tools and showed you just that failure? So instead of scrolling back through a ton of successful output, it only shows you the bits you need to fix so you can focus on that.

```shell
Inch · Review Ruby Documentation
$ bundle exec inch > /dev/null
Failure · Exit Status 10


Re-running Inch verbosely:
$ bundle exec inch

# Undocumented:
┃  U  ↑  Reviewer#review
┃  U  ↑  Reviewer#format
```

Then sometimes you may just want one tool, and you want it to run with the correct settings without remembering all the right flags:

```shell
> bundle exec rubocop --parallel
```

...becomes...

```shell
> rvw rubocop
```

But then other times you want to run multiple tools, but not all of them, so what if you could easily run subsets of those tools in different contexts?

```shell
> rvw security # Zero-in on security issues
> rvw syntax   # Only run syntax tools when you're cleaning up
> rvw ruby     # Only run ruby tools if that's all you're working on
> rvw ci       # Keep CI fast by only running critical tools
> rvw pr       # Run the tools that ensure you're ready to open a pull request
> rvw fast     # Fast tools can be run with reckless abandon
> rvw slow     # Easily run painfully slow tools less frequently
```

And sometimes it's handy to only review specific files or sets of files without having to remember each tool's unique syntax for specificying files:

```shell
> rvw app/models/user.rb
> rvw app/models/user.rb,app/models/organization.rb
> rvw app/**/*.rb
```

Or for those times you only want to review a file based on its state:

```shell
> rvw staged    # Only review staged files
> rvw untracked # Review all of your untracked files
```

Or you may even want to mix and match capabilities:

```shell
> rvw staged ruby
> rvw rubocop staged
```

And since some of these tools can auto-correct in some cases, what if you didn't have to remember which tools could do that or  remember whether the flag is `--write`, `--fix`, `--auto-correct`, or something else?

```shell
> fmt
```

...and what if the `fmt` command worked just like the `rvw` command...

```shell
> fmt staged
> fmt ruby
```

...and since running a handful of tools can frequently mean updates or tools that aren't installed, so what if it could also proactively direct you to installation instructions if a specified tool isn't installed...

```shell
> rvw

Missing · A tool that isn't installed.
$ bundle exec missing > /dev/null
Failure · Missing executable for 'Missing'
  Installation Command:
  bundle exec gem install missing
  Installation Help:
  https://example.com/missing/install
```

And all it takes is a little YAML to set up your desired tools. And chances are good most of the tools you want to use already have common YAML configurations already done for you.

And one more thing. Wouldn't it be nice if you could set up personal defaults that you could use across projects without having to install these tools into every codebase you touch? But, if you happen to be working on a codebase that already had them installed, it would use the codebase settings instead of your personal settings? Yeah, it's gonna do that too.

And that's just the beginning.

Sound nice? Stay in the loop: https://twitter.com/garrettdimon
