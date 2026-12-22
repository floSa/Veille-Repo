# linux-test-project/lcov

> Command-line suite that aggregates coverage data into browsable HTML reports.

## The problem
Raw output from gcov and the like is unreadable on a large project, and each language has its own format. You cannot see what tests are missing.

## What it actually does
It captures C/C++ coverage (including the Linux kernel), converts Python, Perl, LLVM, Cobertura and JaCoCo data to the LCOV format, then generates a hierarchical HTML report. It also computes differential coverage with grouping by date and author. Callback scripts handle Git and quality criteria.

## How it is wired
```mermaid
flowchart TD
  PY["bin/py2lcov"] --> LCOV["bin/lcov"]
  LLVM["bin/llvm2lcov"] --> LCOV
  LCOV --> GENINFO["bin/geninfo"]
  LCOV --> LIB["lib/lcovutil.pm"]
  GEN["bin/genhtml"] --> LIB
  LIB --> XS["LcovUtil.xs"]
  GEN --> CRIT["scripts/criteria.pm"]
```

## Trying it
```bash
git clone https://github.com/linux-test-project/lcov.git
cd lcov
make PREFIX=$HOME/my_lcov install
lcov --directory path/to/my/testcase --capture --output-file app.info
genhtml -o html_report app.info
```

## Cost and gotchas
Free, GPL-2.0. Requires Perl with many modules, sphinx-build for the documentation and g++ 8 minimum for the XS extension. If the extension is missing at load time, the fallback to pure Perl is silent and slow.

## What it is not
It is neither a test runner nor an instrumenter: collection comes from gcov, llvm-cov or Coverage.py. Coverage only exists after the program has run and exited cleanly.

## Alternatives
None named in the README.

## For you
Useful if a pipeline mixes C++ and Python extensions and you want a single report; for Python alone, Coverage.py is enough.
