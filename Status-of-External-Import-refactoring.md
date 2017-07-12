## 2017-07-12

The next major version of External Import may seem long in the coming. My work on it is irregular, but it is steadily making progress and the main goals have already been reached.

The biggest step forward was the refactoring of the `Importer` class. It has become a monster of near 2000 lines of code. I split into a dozen classes and the main class melted down to 700 lines. See: https://github.com/cobwebch/external_import/commit/75083a0544e7d005930bda7602af663543469a10

The main aspect is that the process steps, which were each a method of the `Importer` class are now each a class of its own. This paves the way for a new feature whereby it will be possible to introduce custom steps in the process, which will be better targeted than the many existing hooks.