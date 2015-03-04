## Editor configuration

It is assumed you already have [Package Control](https://github.com/wbond/sublime_package_control) installed.

These should be in your user preferences:
```json
{
	"ensure_newline_at_eof_on_save": true,
	"folder_exclude_patterns":
	[
		"*.egg-info",
		".ipynb_checkpoints",
		".coverage",
		".git",
		".hg",
		".sass-cache",
		".svn",
		".tox",
		"__pycache__",
		"coverage",
		"CVS",
		"node_modules",
		"static_root"
	],
	"rulers":
	[
		79,
		80
	],
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
}
```

Explanation:

* `ensure_newline_at_eof_on_save`: Makes git diffs prettier
* `folder_exclude_patterns`: These are the common names of directories created by other programs that are not source code, and will interfere/slow down sublime text when searching.
* `rulers`: PEP8 Python coding convention dictates that lines should be less than 80 characters. The `79` ruler is a reference for that. I used to think it allowed 80 characters, but I was wrong.
* `translate_tabs_to_spaces`: We never use tabs to indent, Sublime Text knows that Makefiles *do* need tabs, and will use tabs there.
* `trim_trailing_white_space_on_save`: Ensures consistent whitespace between developers so diffs are prettier

It is also strongly suggested to turn off word wrapping too. You can still wrap lines using the "wrap lines" command or with [Wrap Plus]. This is because many other development tools do not wrap lines.


Syntax specific settings
------------------------
In lieu of using Sublime's syntax specific settings, I use an `.editorconfig` file: https://github.com/texastribune/styleguides/blob/gh-pages/.editorconfig


## Tips for navigating code

* Vintage Mode unlocks most VI commands
* Use `Cmd+D` to quickly find where the word under your cursor is used in the same file.
  It respects the same settings as your regular find/replace.
  The setting that works best for code is to turn off "Regular expression", turn on "Case sensitive",
  turn on "Whole word".
* Use the [Jedi] plugin. Not sure what the Python function under your cursor does?
  You can jump directly to the source with this. 
  You'll need to setup your project so it knows where to find site packages like:
```json
{
	"folders":
	[
		{
			"path": "/Users/crc/projects/tribtalk",
			"folder_exclude_patterns":
			[
				".coverage",
				"static_root"
			],
		}
	],
	"settings": {
		"python_interpreter_path": "/Users/crc/env/tribtalk/bin/python",
		"python_package_paths":
		[
			"/Users/crc/env/tribtalk/lib/python2.7/site-packages"
		]
	}
}
```
* Non Sublime Text Tip: Use [ack] and [ag] to quickly answer the question: "Where the hell is this used?"


## Useful packages

* Djaneiro: *very useful* Django HTML Templates syntax highlighting
* EditorConfig: *required* Syntax specific editing settings
* Emmet: *convenient* zen html shortcuts (you can expand `.container>ul>li*5` to html)
* Git: *convenient* useful to git blame the current file
* Jedi: *convenient* Lets you jump around Python code faster and gives better autocomplete.
* Modific: *very useful* shows which lines have changed since the last commit
* [GitGutter](https://github.com/jisaacks/GitGutter): *very useful* similar to Modific
* Pretty JSON: *convenient* re-indent json
* PythonTestRunner: *convenient* a pain to add to your project settings,
  but makes it *very* easy to run the test under your cursor (a huge time saver). Doesn't seem to be maintained.
* SublimeLinter: *very useful* to get linters to not complain about your whitespace
* Tag: *useful* help lint html (mismatched tags) and for re-indenting html
* [VintageEX]: *convenient* If you use vim mode, you should get this too
* [Wrap Plus]: *convenient* Smarter line wrapping (especially useful for pep8 multiline docstrings)

[VintageEX]: https://github.com/SublimeText/VintageEx
[Wrap Plus]: https://github.com/ehuss/Sublime-Wrap-Plus