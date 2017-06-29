How It Works??? How to point version of repo?


JavaScript Code Analyzing Configuration
---------------------------------------

_*Developed by Axioma Teams*_

_Version 1.0.1 ([last commit](http://lab.axioma.lv/code-analysis/jshint/commit/cdb440978af788e2af470d430429e38a717ec75f))_

Developed inspired of [JavaScript Coding Standard Document](http://lab.axioma.lv/library/axioma-docs/blob/master/code/standards-js.md)

#### Setting Up package

http://lab.axioma.lv/library/axioma-docs/blob/master/code/gitlab-ci-configuration.md#setting-up

#### List used of rules

- Force all variable names to use either camelCase style or UPPER_CASE with underscores.
- Prohibit use of == and != in favor of === and !==.
- Enforce tab width of 2 spaces.
- Prohibit use of a variable before it is defined.
- Enforce line length to 100 characters
- Require capitalized names for constructor functions.
- Enforce use of single quotation marks for strings.
- Enforce placing 'use strict' at the top function scope
- Prohibit use of explicitly undeclared variables.
- Warn when variables are defined but never used.

#### Documentation
- [JSHint](http://jshint.com/docs/)
- [Axioma JS Standard Document](http://lab.axioma.lv/library/axioma-docs/blob/master/code/standards-js.md)
