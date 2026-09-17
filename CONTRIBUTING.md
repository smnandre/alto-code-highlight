# Contributing

Discuss proposed changes in the [issue tracker](https://github.com/altophp/code-highlight/issues)
and submit focused pull requests with regression tests. Use PHP 8.4 or later,
install dependencies with `composer install`, and run `composer qa`. Run
`composer cs:fix` to apply style fixes. If no coverage driver is installed,
`vendor/bin/phpunit --no-coverage` runs the tests without collecting coverage.

Keep parser output byte-for-byte faithful to its input. Theme or preview changes
should use the checked-in `tools/docs-showcase` workflow: install its Composer and
npm dependencies, then run `composer docs:generate`, `composer docs:capture`, and
`composer docs:verify`. Review rendered images before including them in a change.
