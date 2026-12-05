# Regexbase.js: Parse, Optimize and Run Regular Expressions in JavaScript

`Regexbase.js` takes a JavaScript regular expression apart. It parses the regular expression into an abstract syntax tree (AST), prints the tree, writes it back as a regular expression, optimizes it without changing what it matches, and runs it with its own backtracking matcher, which counts the work it does. It is the library behind the [Regular Expression Tester](https://www.hvks.com/Numerical/webregular.html) at hvks.com.

Version 2.05 (December 2026). A single file with no dependencies. It runs in the browser and in Node.js.

## Features

- Parses every part of a JavaScript regular expression into a tree: literals, character classes (including the set operations of the `v` flag), escapes (`\d`, `\p{L}`, `\u{1F600}`, `\xHH`, `\cX`, `\k<name>`, back references), quantifiers (greedy and lazy), capturing, named and non-capturing groups, lookaheads, lookbehinds, alternations and anchors.
- Prints the tree as an indented list, and writes any tree back as a regular expression.
- Optimizes a regular expression with one rule: the result finds the same matches, at the same places, with the same capturing groups. Anything that cannot be rewritten safely is reported as a warning or a note instead.
- Warns about catastrophic backtracking, alternatives that are never reached, parts that can never match, unused capturing groups, and flags without effect.
- Runs a regular expression with its own matcher, which follows the ECMAScript specification and gives the same results as `RegExp.exec()`, including groups that took no part in a match and named groups. It also counts backtracking steps, visited nodes and characters processed.
- Includes 88 optimizer test cases and checks that compare the optimized regular expression and the matcher with JavaScript's own engine.

## Installation

In a web page:

```html
<script src="src/Regexbase.js"></script>
```

This defines the global functions and the classes `RegexASTHandler` and `RegexNode`.

In Node.js, `Regexbase.js` does not export anything, so load it into the global scope:

```js
const fs = require("fs"), vm = require("vm");
vm.runInThisContext(fs.readFileSync("./src/Regexbase.js", "utf8"));
// parseRegextoAST, optimizeAST, ASTtoRegex, ... are now available
```

## Quick start

`RegexASTHandler` binds the functions together:

```js
const h = new RegexASTHandler(/[a-zA-Z_][0-9a-zA-Z_]*/g);
console.log(h.toString());
// 1: ROOT: Child[2], Seq=1
// 2:    CHAR_CLASS: Value=[a-zA-Z_], Parent=1, Seq=2
// 3:    QUANTIFIER: Value=*: Child[1], Parent=1, Seq=3
// 4:       CHAR_CLASS: Value=[0-9a-zA-Z_], Parent=3, Seq=4

h.optimize();   // "Rewrote the character class [0-9a-zA-Z_] as \w"
h.toRegex();    // "[a-zA-Z_]\w*"
```

The same steps with the functions themselves:

```js
const ast = parseRegextoAST(/[a-zA-Z_][0-9a-zA-Z_]*/g);   // a RegExp or a string
console.log(ASTtoString(ast));                            // the tree as text
const changes = optimizeAST(ast);                          // optimizes the tree in place
const optimized = new RegExp(ASTtoRegex(ast), "g");        // /[a-zA-Z_]\w*/g
```

`ASTtoRegex()` returns the source without slashes or flags; the flags of the original stay in `ast.flags`.

## The syntax tree

Each node is a `RegexNode` with `type`, `value`, `parent` and `children`. The node types are `ROOT`, `LITERAL`, `CHAR_CLASS`, `PREDEFINED_CLASS`, `ESCAPED_CHAR`, `QUANTIFIER`, `CAPTURING`, `NAMED_CAPTURING`, `NON_CAPTURING`, `LOOKAHEAD`, `NEGATIVE_LOOKAHEAD`, `LOOKBEHIND`, `NEGATIVE_LOOKBEHIND`, `ALTERNATION`, `ANCHOR_START` and `ANCHOR_END`:

```js
console.log(ASTtoString(parseRegextoAST(/^(?<y>\d{4})(?:-|\.)(?<!x)(?=\d)\1.$/)));
```

```
1: ROOT: Child[8], Seq=1
2:    ANCHOR_START: Value=^, Parent=1, Seq=2
3:    NAMED_CAPTURING: Value=y: Child[1], Parent=1, Seq=3
4:       QUANTIFIER: Value={4}: Child[1], Parent=3, Seq=4
5:          PREDEFINED_CLASS: Value=\d, Parent=4, Seq=5
6:    NON_CAPTURING: Child[1], Parent=1, Seq=6
7:       ALTERNATION: Child[2], Parent=6, Seq=7
8:          LITERAL: Value=-, Parent=7, Seq=8
9:          ESCAPED_CHAR: Value=., Parent=7, Seq=9
10:    NEGATIVE_LOOKBEHIND: Child[1], Parent=1, Seq=10
11:       LITERAL: Value=x, Parent=10, Seq=11
12:    LOOKAHEAD: Child[1], Parent=1, Seq=12
13:       PREDEFINED_CLASS: Value=\d, Parent=12, Seq=13
14:    ESCAPED_CHAR: Value=1, Parent=1, Seq=14
15:    LITERAL: Value=., Parent=1, Seq=15
16:    ANCHOR_END: Value=$, Parent=1, Seq=16
```

The parser reads the regular expression as JavaScript does with the same flags. For example, `\p{L}` is a Unicode property only with the `u` or `v` flag, and a `{` that does not start a valid quantifier is an ordinary character.

## Optimizing

`optimizeAST(ast)` rewrites the tree in place and returns the changes and warnings as text, one per line. A rewrite is made only when the optimized regular expression finds the same matches, at the same places, with the same capturing groups. JavaScript takes the first alternative that matches, not the longest, so alternatives are never reordered:

```js
const ast = parseRegextoAST(/(a+)+b|apple|applecare/);
console.log(optimizeAST(ast));
console.log(ASTtoRegex(ast));    // (a+)+b|apple(?:care)??
```

```
Factored out the common start "apple" of apple|applecare: apple(?:care)??
Warning: in (a+)+b|apple|applecare, "applecare" comes after "apple", which is the start of it. ...
Warning: (a+)+ repeats a part that itself repeats, and the text can be split between the two repeats
in many ways. On a text that almost matches, the time can grow exponentially with its length
(catastrophic backtracking). ...
Note: capturing group 1 is not used inside the regular expression. ...
```

The optimizer simplifies quantifiers (`a{1,}` → `a+`), character classes (`[0-9a-zA-Z_]` → `\w`), alternations (`cat|car` → `ca[rt]`, `a|b|c` → `[a-c]`), non-capturing groups and lookarounds that are not needed, repeated parts (`\d\d\d` → `\d{3}`), and lazy quantifiers that can safely be greedy (`\d+?x` → `\d+x`).

Do not expect much speed from it. With a modern engine such as V8, the optimized regular expressions run at about the same speed as the originals. The real value is in the warnings, above all about catastrophic backtracking, and in shorter regular expressions that are easier to read.

## Matching with the syntax tree

`createRegexAstIterator(ast, input, modifiers)` finds the matches one after the other, as `String.matchAll()` does with the `g` flag and `RegExp.exec()` does without it. Each match is an array `[text, $1, $2, ...]` with `index` and `groups`:

```js
const ast = parseRegextoAST(/(\d{4})-(\d{2})-(\d{2})/g);
for (const m of createRegexAstIterator(ast, "Due 2026-12-05, paid 2026-12-24", "g"))
  console.log(m.index, [...m]);
// 4  [ '2026-12-05', '2026', '12', '05' ]
// 21 [ '2026-12-24', '2026', '12', '24' ]
```

The matcher backtracks as JavaScript does, so `/(a|ab)(c|bcd)(d*)/` on `"abcd"` gives `["abcd", "a", "bcd", ""]`. It keeps its own backtracking stack, so long inputs and many repetitions do not overflow the call stack.

`executeAST(ast, input, modifiers, startIndex)` makes one match attempt at `startIndex`. It returns `{ matches, namedGroups, index, nextIndex, stats }`, or `null` when there is no match there. The statistics include `backtrackCount`, `maxBacktrackDepth`, `backtrackDistance`, `nodesVisited`, `nodeTypeMatches`, `nodeTypeFailures`, `inputCharactersProcessed` and `executionTime`. The iterator collects them over all matches in `getStats()`.

`createRegexIterator(regex, input)` gives the same kind of iterator for JavaScript's own engine.

## Testing

- `OptimizationTests()` runs the 88 test cases in `testCases`. It checks each optimized result against the expected one, and checks with `regexEquivalenceCheck()` that the original and optimized regular expressions find the same matches. It returns the report as text and ends with `Total pass 88  Total fail 0`.
- `regexEquivalenceCheck(re1, re2)` runs two regular expressions on random texts built from their own characters and words. It returns `null` when no difference is found, or a text on which they differ:

  ```js
  regexEquivalenceCheck(/a*?$/, /$/);
  // { text: "  -\n_a", original: ['5:"a"', '6:""'], optimized: ['6:""'] }
  ```
- `debugAndCompareMatches(regex, input, modifiers)` compares the first match of the syntax-tree matcher with `RegExp.exec()` and prints both.

The matcher in version 2.05 was compared with `RegExp.exec()` in Node.js on 24,000 random regular expressions, with ten flag combinations and three texts each. All 471,072 results were the same: matches, positions, groups and named groups.

## API overview

| Group | Members |
|---|---|
| Classes | `RegexNode` (`type`, `value`, `parent`, `children`, `addChild`), `RegexASTHandler` (`toString`, `toRegex`, `optimize`, `createIterator`) |
| Parse and print | `parseRegextoAST`, `ASTtoString`, `ASTtoRegex` |
| Optimize | `optimizeAST` |
| Match | `executeAST`, `compileAST`, `createRegexAstIterator`, `createRegexIterator` |
| Test | `OptimizationTests`, `testCases`, `regexEquivalenceCheck`, `debugAndCompareMatches` |

## Documentation

The `docs` folder holds the user manual and three papers:

- [HVE ParseRegex Manual](docs/HVE%20ParseRegex%20Manual.pdf): every function with its parameters, return value and examples.
- [Exploring Regular Expressions with Practical Examples](docs/HVE%20Exploring%20Regular%20Expression%20with%20partical%20examples.pdf): regular expressions for everyday problems, explained part by part.
- [Decomposing Regular Expressions](docs/HVE%20Decomposing%20regular%20expression.pdf): how a regular expression is broken down into its components.
- [Optimizing Regular Expressions](docs/HVE%20Optimizing%20regular%20expression.pdf): the syntax tree, the optimizer and how much it is worth.

The change record at the top of `src/Regexbase.js` lists every change.

## License

Copyright (c) 2024-2026 Henrik Vestermark. Subject to the Henrik Vestermark Software License Agreement; see the header of `src/Regexbase.js` and <https://www.hvks.com/license.html>.

Contact: hve@hvks.com

- Web: [www.hvks.com](https://www.hvks.com)
- Regular Expression Tester: [www.hvks.com/Numerical/webregular.html](https://www.hvks.com/Numerical/webregular.html)
- Other JavaScript libraries: [www.hvks.com/Numerical/js.html](https://www.hvks.com/Numerical/js.html)
