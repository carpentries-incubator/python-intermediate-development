---
title: 2.5 Optional Exercises for Section 2
start: no
teaching: 0
exercises: 45
---

::::::::::::::::::::::::::::::::::::::: objectives

- Further explore how to measure and use test coverage.
- Use `pytest` parametrization IDs and command-line options to label, filter, and inspect test runs.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- What is a desirable way to measure and use test coverage?
- How can we make parametrized test output more readable and run or inspect individual tests with `pytest`?

::::::::::::::::::::::::::::::::::::::::::::::::::

This episode holds some optional exercises for section 2.
The exercises have an explorative nature, so feel free to go off in any direction that interests you.
You will be looking at some tools that either complement or are alternatives to those already introduced.
Even if you find something that you really like,
we still recommend sticking with the tools that were introduced prior to this episode when you move onto other sections of the course.

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Apply to your own project(s)

Apply what you learned in this section to your own project(s).
You can think of adding unit tests, add continuous integration pipelines,
or measure the test coverage of your project(s)
This is the time to ask any questions to your instructors or helpers.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Branch coverage versus line coverage

For your test coverage, have a look at the concept of
[branch coverage](https://about.codecov.io/blog/line-or-branch-coverage-which-type-is-right-for-you/)
as opposed to just line coverage.
Which do you prefer and why?

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Desirable test coverage

Look at the projects below and see how much test coverage they have.
Should 100% line (or branch) coverage always be the goal? Why or why not?

- [pytest](https://github.com/pytest-dev/pytest)
- [pyjokes](https://github.com/pyjokes/pyjokes)
- [scikit-learn](https://github.com/scikit-learn/scikit-learn)

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Coverage badges

Try to add a [coverage badge](https://github.com/marketplace/actions/coverage-badge) to the inflammation project.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Label parametrized test cases with `ids`

When you run a parametrized test with `pytest -v`, `pytest` automatically generates a label for each test case from its input values.
For simple numbers this can produce cryptic names such as `my_test[1-2-None]`, and for nested lists or arrays (like those in `tests/test_models.py`) it falls back to generic placeholders:

```output
tests/test_models.py::test_daily_max[test0-expected0] PASSED             [ 33%]
tests/test_models.py::test_daily_max[test1-expected1] PASSED             [ 66%]
tests/test_models.py::test_daily_max[test2-expected2] PASSED             [100%]
```

If one of those cases fails, it is not immediately obvious *which* scenario broke without opening the test file and counting entries.

1. Run `python3 -m pytest -v tests/test_models.py` and inspect the default names `pytest` assigns to your parametrized tests.
2. Add the optional `ids` argument to `@pytest.mark.parametrize` for `test_daily_max` (and optionally `test_daily_mean` and `test_daily_min`) in `tests/test_models.py` to give each test case a descriptive label.
3. Re-run `python3 -m pytest -v tests/test_models.py` and compare the output.

Consult the [pytest parametrization documentation](https://docs.pytest.org/en/stable/how-to/parametrize.html) if you want to explore additional options such as `pytest.param(..., id="...")`.

:::::::::::::::  solution

## Solution

Pass a list of strings to the `ids` parameter of `@pytest.mark.parametrize`, matching the order of the test cases:

```python
@pytest.mark.parametrize(
    "test, expected",
    [
        ([[0, 0, 0], [0, 0, 0], [0, 0, 0]], [0, 0, 0]),
        ([[4, 2, 5], [1, 6, 2], [4, 1, 9]], [4, 6, 9]),
        ([[4, -2, 5], [1, -6, 2], [-4, -1, 9]], [4, -1, 9]),
    ],
    ids=["zeros", "positive-integers", "mixed-sign-integers"],
)
def test_daily_max(test, expected):
    """Test max function works for zeroes, positive integers, mix of positive/negative integers."""
    npt.assert_array_equal(daily_max(np.array(test)), np.array(expected))
```

Re-running `python3 -m pytest -v tests/test_models.py` now displays human-readable test names:

```output
tests/test_models.py::test_daily_max[zeros] PASSED                       [ 33%]
tests/test_models.py::test_daily_max[positive-integers] PASSED           [ 66%]
tests/test_models.py::test_daily_max[mixed-sign-integers] PASSED         [100%]
```

If your parameter list grows long, you can alternatively keep each label right beside its data using `pytest.param(..., id="zeros")` so the IDs cannot drift out of sync with the test cases.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::  challenge

## Exercise: Select specific tests and inspect runs with `pytest` CLI options

As a test suite grows, running every test every time you debug a single failure becomes slow and noisy.
`pytest` provides several command-line flags that make day-to-day debugging much faster (see the [pytest usage documentation](https://docs.pytest.org/en/stable/how-to/usage.html)):

- `-v` (`--verbose`): list each test and parametrized case by its full name instead of printing a single dot per test.
- `-k EXPRESSION`: run only tests whose names (including parametrized IDs) match a substring or boolean expression (`and`, `or`, `not`).
- `-x` (`--exitfirst`): stop the test run immediately after the first failing test instead of running the remainder of the suite.
- `-s` (`--capture=no`): disable stdout/stderr capture so `print()` statements in your code or tests appear live in the terminal even for passing tests.

Try these options on `tests/test_models.py`:

1. Run only a single parametrized sub-test of `test_daily_max` using `-k` and `-v`.
   Always quote the `-k` pattern (for example, `python3 -m pytest -v -k "test_daily_max[mixed-sign-integers]"`) so shells such as `zsh` do not treat the square brackets `[` and `]` as filename wildcards.
2. Use a boolean `-k` expression to run all tests matching either `daily_max` or `daily_min`, or all parametrized cases labelled `zeros`.
3. Temporarily add a `print(test)` statement inside `test_daily_max`, then compare running `python3 -m pytest tests/test_models.py` with and without `-s`.
4. Temporarily introduce a deliberate wrong expected value in two test cases, then compare running `python3 -m pytest tests/test_models.py` with and without `-x`.
5. Remove your temporary edits when finished and confirm the test suite passes again.

:::::::::::::::  solution

## Solution

1. Run a single parametrized sub-test (quoted for cross-shell compatibility across `bash`, `zsh`, and Git Bash):

```bash
$ python3 -m pytest -v -k "test_daily_max[mixed-sign-integers]" tests/test_models.py
```

```output
collected 3 items / 2 deselected / 1 selected

tests/test_models.py::test_daily_max[mixed-sign-integers] PASSED         [100%]

======================= 1 passed, 2 deselected in 0.05s ========================
```

Without quotes, `zsh` attempts to expand `[mixed-sign-integers]` as a glob pattern and fails with `no matches found` before `pytest` even starts.

2. Combine patterns with boolean keywords:

```bash
$ python3 -m pytest -v -k "daily_max or daily_min" tests/test_models.py
$ python3 -m pytest -v -k "zeros" tests/test_models.py
```

3. Observe captured versus live standard output:

```bash
$ python3 -m pytest -v -k "test_daily_max[zeros]" tests/test_models.py
$ python3 -m pytest -v -s -k "test_daily_max[zeros]" tests/test_models.py
```

Without `-s`, `pytest` hides `print()` output for passing tests; with `-s`, the printed array is shown immediately in the terminal.

4. Stop at the first failure:

```bash
$ python3 -m pytest -x tests/test_models.py
```

With `-x`, `pytest` halts as soon as the first test fails rather than executing the second broken case, which saves time when diagnosing failures in large suites (you can also use `--maxfail=2` to stop after a chosen number of failures).

5. Revert your temporary changes in `tests/test_models.py` and re-run `python3 -m pytest tests/test_models.py` to confirm all tests pass.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::




