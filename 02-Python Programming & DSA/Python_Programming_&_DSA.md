# Python Programming & DSA — Project Tree

```text
02-Python Programming & DSA/
├── 01-Programming & Computational Thinking/
│   ├── 00-Shared_Standards_and_Templates/
│   │   ├── README.md
│   │   ├── architecture-decision-record-template.md
│   │   ├── code-review-checklist.md
│   │   ├── coding-exercise-template.md
│   │   ├── completion-evidence-template.md
│   │   ├── lesson-template.md
│   │   ├── project-readme-template.md
│   │   ├── security-and-data-handling-checklist.md
│   │   └── test-plan-and-edge-case-template.md
│   ├── C01-Programming and Computational Thinking Foundations/
│   │   ├── 00-Stage-1-Overview/
│   │   │   ├── SC01-Learning-Planning-Prerequisites-and-Progress/
│   │   │   │   ├── core-vs-specialist-topic-map.md
│   │   │   │   ├── learning-plan.md
│   │   │   │   ├── prerequisite-and-learning-sequence.md
│   │   │   │   ├── progress-tracker.md
│   │   │   │   └── stage-2-and-stage-3-boundary-map.md
│   │   │   ├── SC02-Engineering-Verification-Sources-and-Completion/
│   │   │   │   ├── ai-assisted-coding-verification-rules.md
│   │   │   │   ├── project-acceptance-and-evidence-standard.md
│   │   │   │   ├── source-and-version-register.md
│   │   │   │   └── stage-completion-gates.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-personal-expense-ledger-cli/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── ledger/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── ledger.py
│   │   │   │   │   │       ├── storage.py
│   │   │   │   │   │       └── validation.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_ledger.py
│   │   │   │   │       └── test_storage.py
│   │   │   │   ├── 01-personal-expense-ledger-cli.md
│   │   │   │   ├── 02-log-investigation-and-reliability-cli/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── loginspect/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── filters.py
│   │   │   │   │   │       ├── parser.py
│   │   │   │   │   │       └── report.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_parser.py
│   │   │   │   │       └── test_report.py
│   │   │   │   ├── 02-log-investigation-and-reliability-cli.md
│   │   │   │   ├── 03-data-quality-and-transformation-pipeline/
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── config.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── orders.csv
│   │   │   │   │   ├── data-contract.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── dqpipe/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── pipeline.py
│   │   │   │   │   │       └── rules.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_pipeline.py
│   │   │   │   │       └── test_rules.py
│   │   │   │   ├── 03-data-quality-and-transformation-pipeline.md
│   │   │   │   ├── 04-rule-based-risk-review-engine/
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── config/
│   │   │   │   │   │   └── rules.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── transactions.csv
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── riskreview/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── engine.py
│   │   │   │   │   │       ├── io.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       └── rules.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── golden/
│   │   │   │   │       │   └── decisions.jsonl
│   │   │   │   │       ├── test_engine.py
│   │   │   │   │       └── test_io_cli.py
│   │   │   │   ├── 04-rule-based-risk-review-engine.md
│   │   │   │   ├── 05-inventory-management-system/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── inventory/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       ├── repository.py
│   │   │   │   │   │       ├── service.py
│   │   │   │   │   │       └── validation.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_models.py
│   │   │   │   │       ├── test_repository.py
│   │   │   │   │       └── test_service.py
│   │   │   │   ├── 05-inventory-management-system.md
│   │   │   │   ├── 06-reusable-python-validation-library/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .github/
│   │   │   │   │   │   └── workflows/
│   │   │   │   │   │       └── ci.yml
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── validationkit/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── contracts.py
│   │   │   │   │   │       ├── decorators.py
│   │   │   │   │   │       ├── errors.py
│   │   │   │   │   │       └── validators.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_contracts.py
│   │   │   │   │       ├── test_errors.py
│   │   │   │   │       ├── test_packaging.py
│   │   │   │   │       └── test_validators.py
│   │   │   │   ├── 06-reusable-python-validation-library.md
│   │   │   │   ├── 07-concurrent-api-data-collector/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── collector/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── async_runner.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── client.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── process_runner.py
│   │   │   │   │   │       ├── retry.py
│   │   │   │   │   │       └── thread_runner.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── fixtures/
│   │   │   │   │       │   └── README.md
│   │   │   │   │       ├── test_client.py
│   │   │   │   │       ├── test_concurrency.py
│   │   │   │   │       ├── test_retry.py
│   │   │   │   │       └── test_timeout_and_cancellation.py
│   │   │   │   ├── 07-concurrent-api-data-collector.md
│   │   │   │   ├── 08-streaming-log-processing-toolkit/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── streamlogs/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── aggregate.py
│   │   │   │   │   │       ├── benchmark.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── parser.py
│   │   │   │   │   │       └── stream.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_aggregate.py
│   │   │   │   │       ├── test_memory_regression.py
│   │   │   │   │       ├── test_parser.py
│   │   │   │   │       └── test_stream.py
│   │   │   │   ├── 08-streaming-log-processing-toolkit.md
│   │   │   │   ├── 09-plugin-based-task-execution-engine/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── taskengine/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── contracts.py
│   │   │   │   │   │       ├── plugins.py
│   │   │   │   │   │       ├── registry.py
│   │   │   │   │   │       └── runner.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_contracts.py
│   │   │   │   │       ├── test_plugin_isolation.py
│   │   │   │   │       ├── test_registry.py
│   │   │   │   │       └── test_runner.py
│   │   │   │   ├── 09-plugin-based-task-execution-engine.md
│   │   │   │   ├── 10-production-python-application/
│   │   │   │   │   ├── .env.example
│   │   │   │   │   ├── .github/
│   │   │   │   │   │   └── workflows/
│   │   │   │   │   │       └── ci.yml
│   │   │   │   │   ├── .gitignore
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── acceptance-criteria.md
│   │   │   │   │   ├── architecture-and-decisions.md
│   │   │   │   │   ├── benchmark-report.md
│   │   │   │   │   ├── config.toml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── learning-notes.md
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── release-checklist.md
│   │   │   │   │   ├── runbook.md
│   │   │   │   │   ├── security-review.md
│   │   │   │   │   ├── src/
│   │   │   │   │   │   └── prodapp/
│   │   │   │   │   │       ├── __init__.py
│   │   │   │   │   │       ├── cli.py
│   │   │   │   │   │       ├── config.py
│   │   │   │   │   │       ├── errors.py
│   │   │   │   │   │       ├── logging_setup.py
│   │   │   │   │   │       ├── models.py
│   │   │   │   │   │       ├── service.py
│   │   │   │   │   │       └── storage.py
│   │   │   │   │   └── tests/
│   │   │   │   │       ├── test_cli.py
│   │   │   │   │       ├── test_failure_recovery.py
│   │   │   │   │       ├── test_integration.py
│   │   │   │   │       ├── test_security.py
│   │   │   │   │       └── test_unit.py
│   │   │   │   ├── 10-production-python-application.md
│   │   │   │   └── README.md
│   │   │   └── README.md
│   │   ├── 01-Computational-Thinking-and-Program-Design/
│   │   │   ├── SC01-Computation-Expressions-and-Control-Basics/
│   │   │   │   ├── 01-algorithms-programs-and-data.md
│   │   │   │   ├── 02-values-expressions-statements-and-variables.md
│   │   │   │   ├── 03-input-process-output.md
│   │   │   │   └── 04-sequence-selection-iteration-and-abstraction.md
│   │   │   ├── SC02-Problem-Decomposition-State-and-Program-Modelling/
│   │   │   │   ├── 05-problem-decomposition.md
│   │   │   │   ├── 07-pseudocode-flowcharts-and-dry-runs.md
│   │   │   │   └── 08-state-and-state-modelling.md
│   │   │   ├── SC03-Requirements-Correctness-and-Debugging/
│   │   │   │   ├── 06-preconditions-postconditions-and-edge-cases.md
│   │   │   │   ├── 09-requirements-constraints-and-test-cases-before-coding.md
│   │   │   │   ├── 10-loop-invariants-and-basic-correctness-reasoning.md
│   │   │   │   └── 11-debugging-by-tracing-and-checking-assumptions.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-trace-and-test-a-small-business-rule-algorithm.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Computational-Thinking-and-Program-Design.md
│   │   ├── 02-Python-Core-Language-and-Data-Types/
│   │   │   ├── SC01-Interpreter-Syntax-Variables-and-Console-IO/
│   │   │   │   ├── 01-python-files-interpreter-repl-and-indentation.md
│   │   │   │   ├── 02-comments-naming-keywords-and-reading-syntax-errors.md
│   │   │   │   ├── 03-variables-basic-types-and-none.md
│   │   │   │   └── 04-input-print-and-console-formatting.md
│   │   │   ├── SC02-Numeric-Types-Operators-and-Precision/
│   │   │   │   ├── 05-integer-float-complex-bool-and-numeric-representations.md
│   │   │   │   ├── 06-operators-and-precedence.md
│   │   │   │   ├── 07-floating-point-precision-rounding-and-isclose.md
│   │   │   │   └── 08-decimal-fractions-and-choosing-numeric-types.md
│   │   │   ├── SC03-Strings-and-Text-Operations/
│   │   │   │   ├── 09-strings-indexing-slicing-and-formatting.md
│   │   │   │   └── 10-string-methods-split-join-strip-and-search.md
│   │   │   ├── SC04-Lists-Tuples-and-Sequence-Operations/
│   │   │   │   ├── 11-lists-mutation-copying-and-aliasing.md
│   │   │   │   ├── 12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md
│   │   │   │   ├── 13-tuples-and-unpacking.md
│   │   │   │   └── 14-tuple-methods-starred-unpacking-and-swap.md
│   │   │   ├── SC05-Dictionaries-Sets-and-Membership/
│   │   │   │   ├── 15-dictionaries-and-lookups.md
│   │   │   │   ├── 16-dictionary-methods-iteration-get-update-and-missing-keys.md
│   │   │   │   ├── 17-sets-and-unique-values.md
│   │   │   │   └── 18-set-operations-frozenset-and-membership.md
│   │   │   ├── SC06-Type-Conversion-Object-Semantics-and-Builtins/
│   │   │   │   ├── 19-type-conversion-and-truthiness.md
│   │   │   │   ├── 20-mutability-and-immutability.md
│   │   │   │   ├── 21-object-identity-is-equality-and-hashability.md
│   │   │   │   ├── 22-builtins-len-sum-min-max-abs-round-and-type.md
│   │   │   │   └── 23-none-sentinels-and-missing-vs-empty-values.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-interactive-expense-and-temperature-calculator.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Python-Core-Language-and-Data-Types.md
│   │   ├── 03-Control-Flow-and-Iteration/
│   │   │   ├── SC01-Conditionals-Boolean-Logic-and-Expressions/
│   │   │   │   ├── 01-conditionals-guards-and-boolean-logic.md
│   │   │   │   └── 02-short-circuiting-chained-comparisons-and-conditional-expressions.md
│   │   │   ├── SC02-Loops-Iteration-Tools-and-Collection-Predicates/
│   │   │   │   ├── 03-for-while-loops-and-loop-control.md
│   │   │   │   ├── 04-range-enumerate-zip-and-reversed.md
│   │   │   │   ├── 05-nested-loops-break-continue-pass-and-loop-else.md
│   │   │   │   └── 06-any-all-and-sorted-in-control-flow.md
│   │   │   ├── SC03-Pattern-Matching-and-Assignment-Expressions/
│   │   │   │   ├── 07-structural-pattern-matching.md
│   │   │   │   └── 08-assignment-expressions-and-walrus-operator.md
│   │   │   ├── SC04-Loop-Correctness-and-Trace-Testing/
│   │   │   │   └── 09-loop-termination-invariants-and-basic-trace-tests.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-transaction-classifier-and-summary.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Control-Flow-and-Iteration.md
│   │   ├── 04-Functions-Scope-and-Functional-Programming/
│   │   │   ├── SC01-Function-Definitions-Arguments-and-Call-Contracts/
│   │   │   │   ├── 01-functions-parameters-and-return-values.md
│   │   │   │   ├── 02-function-arguments-defaults-and-docstrings.md
│   │   │   │   ├── 03-argument-binding-object-sharing-and-mutable-defaults.md
│   │   │   │   ├── 04-args-kwargs-and-call-site-unpacking.md
│   │   │   │   └── 05-positional-only-keyword-only-and-star-argument-design.md
│   │   │   ├── SC02-Scope-Namespaces-Closures-and-Binding/
│   │   │   │   ├── 06-scope-lifetime-and-global-state.md
│   │   │   │   ├── 07-legb-namespaces-and-name-resolution.md
│   │   │   │   ├── 11-closures-and-captured-variables.md
│   │   │   │   └── 12-nonlocal-and-late-binding-pitfalls.md
│   │   │   ├── SC03-First-Class-Functions-and-Functional-Operations/
│   │   │   │   ├── 08-first-class-functions-and-callables.md
│   │   │   │   ├── 09-lambda-expressions-and-when-not-to-use-them.md
│   │   │   │   └── 10-map-filter-reduce-and-sorting-with-key-functions.md
│   │   │   ├── SC04-Pure-Functions-Composition-and-Design-Verification/
│   │   │   │   ├── 13-pure-functions-and-side-effects.md
│   │   │   │   ├── 14-pure-functions-immutability-and-higher-order-functions.md
│   │   │   │   ├── 15-function-composition-and-small-testable-interfaces.md
│   │   │   │   ├── 16-assertions-table-driven-examples-and-edge-case-checks.md
│   │   │   │   └── 17-function-design-review-and-refactoring-checklist.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-reusable-business-rule-function-library.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── functions-and-oop-gap-practice-review.md
│   │   │   ├── functions-and-oop-gap-review.md
│   │   │   ├── practice-questions.md
│   │   │   ├── roadmap-Functions-Scope-and-Functional-Programming.md
│   │   │   └── roadmap-Functions-and-OOP-Gap-Lessons.md
│   │   └── 05-Problem-Solving-Collections-and-Algorithmic-Habits/
│   │       ├── SC01-Collection-Processing-Grouping-and-Deduplication/
│   │       │   ├── 01-search-count-filter-map-and-aggregate.md
│   │       │   └── 02-grouping-deduplication-and-sorting.md
│   │       ├── SC02-Complexity-Data-Structure-Selection-and-Recursion/
│   │       │   ├── 03-big-o-time-and-space-complexity.md
│   │       │   ├── 04-choosing-lists-dictionaries-sets-stacks-and-queues.md
│   │       │   └── 06-recursion-basics.md
│   │       ├── SC03-Comprehensions-Sorting-and-Readability/
│   │       │   ├── 05-comprehensions-and-readable-code.md
│   │       │   ├── 08-sorting-stability-key-functions-and-multiple-keys.md
│   │       │   ├── 09-nested-comprehensions-and-when-to-prefer-loops.md
│   │       │   └── 10-common-collection-bugs-and-readability-review.md
│   │       ├── SC04-Parsing-and-Regular-Expressions/
│   │       │   └── 07-basic-parsing-and-regular-expressions.md
│   │       ├── Projects/
│   │       │   ├── 01-group-and-deduplicate-order-records.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md
│   ├── C02-Practical Python and Data Processing/
│   │   ├── 06-Exceptions-Validation-and-Resource-Management/
│   │   │   ├── SC01-Error-Taxonomy-and-Exception-Handling/
│   │   │   │   ├── 01-exceptions-validation-and-useful-errors.md
│   │   │   │   ├── 02-syntax-runtime-and-logic-errors-and-tracebacks.md
│   │   │   │   ├── 03-try-except-else-finally-and-raise.md
│   │   │   │   ├── 04-exception-hierarchy-specific-catches-and-cleanup.md
│   │   │   │   └── 06-exception-chaining-notes-and-custom-hierarchies.md
│   │   │   ├── SC02-Resource-Lifetime-and-Cleanup/
│   │   │   │   └── 05-with-statement-resource-lifetime-and-file-handle-cleanup.md
│   │   │   ├── SC03-Boundary-Validation-and-Recovery-Policy/
│   │   │   │   ├── 07-validation-at-boundaries-and-fail-fast-vs-recovery.md
│   │   │   │   └── 08-assertions-are-not-untrusted-input-validation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-validated-input-and-resource-cleanup-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Exceptions-Validation-and-Resource-Management.md
│   │   ├── 07-Text-Files-Structured-Data-and-CLI-Programs/
│   │   │   ├── SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/
│   │   │   │   ├── 01-reading-and-writing-text-files.md
│   │   │   │   ├── 02-pathlib-and-portable-paths.md
│   │   │   │   ├── 05-encodings-and-newlines.md
│   │   │   │   └── 12-safe-paths-file-overwrite-and-untrusted-input-basics.md
│   │   │   ├── SC02-Structured-Data-and-Incremental-Processing/
│   │   │   │   ├── 03-csv-files.md
│   │   │   │   ├── 04-json-and-serialization.md
│   │   │   │   ├── 10-streaming-files-line-by-line-and-large-file-safety.md
│   │   │   │   └── 11-jsonl-and-incremental-record-processing.md
│   │   │   ├── SC03-CLI-Streams-Logging-and-Configuration/
│   │   │   │   ├── 06-command-line-arguments-with-argparse.md
│   │   │   │   ├── 07-standard-streams-and-exit-codes.md
│   │   │   │   ├── 08-logging-versus-print.md
│   │   │   │   └── 09-environment-configuration-and-input-validation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-csv-to-json-cli-with-malformed-record-handling.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Text-Files-Structured-Data-and-CLI-Programs.md
│   │   ├── 14-Standard-Library-Toolkit/
│   │   │   ├── SC01-Time-Numeric-and-Statistical-Utilities/
│   │   │   │   ├── 01-datetime-timezones-and-timestamps.md
│   │   │   │   ├── 04-math-decimal-fractions-and-numerical-utilities.md
│   │   │   │   ├── 05-time-monotonic-perf-counter-and-duration-measurement.md
│   │   │   │   └── 13-random-and-statistics.md
│   │   │   ├── SC02-Collections-Iteration-and-Functional-Utilities/
│   │   │   │   ├── 02-counter-defaultdict-and-deque.md
│   │   │   │   ├── 03-functools-cache-and-partial.md
│   │   │   │   ├── 06-bisect-heapq-and-sorted-collection-utilities.md
│   │   │   │   ├── 07-itertools-and-iteration-recipes.md
│   │   │   │   └── 08-operator-and-functional-composition.md
│   │   │   ├── SC03-Filesystem-Archives-Processes-and-Portability/
│   │   │   │   ├── 09-shutil-tempfile-zipfile-and-tarfile.md
│   │   │   │   ├── 10-subprocess-and-running-external-commands-safely.md
│   │   │   │   └── 17-pathlib-os-and-platform-portability-review.md
│   │   │   ├── SC04-Database-Access-and-Transaction-Lifecycle/
│   │   │   │   ├── 11-sqlite3-embedded-database.md
│   │   │   │   └── 20-database-connections-transactions-commit-rollback-and-resource-cleanup.md
│   │   │   ├── SC05-Security-Identifiers-and-Configuration/
│   │   │   │   ├── 12-hashlib-hmac-secrets-and-uuid.md
│   │   │   │   └── 14-tomllib-and-configparser.md
│   │   │   ├── SC06-Networking-and-HTTP-Clients/
│   │   │   │   ├── 15-urllib-sockets-and-http-server-basics.md
│   │   │   │   └── 19-practical-http-clients-with-requests-or-httpx.md
│   │   │   ├── SC07-Object-Copying-Context-and-Resource-Composition/
│   │   │   │   ├── 16-weakref-contextvars-and-copy.md
│   │   │   │   └── 18-contextlib-resource-composition-and-cleanup-recipes.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-standard-library-file-and-time-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Standard-Library-Toolkit.md
│   │   ├── 15-Bytes-Binary-Data-and-Advanced-Text-Processing/
│   │   │   ├── SC01-Binary-Representation-and-Binary-Formats/
│   │   │   │   ├── 01-bytes-bytearray-and-memoryview.md
│   │   │   │   └── 02-struct-and-binary-file-formats.md
│   │   │   ├── SC02-Unicode-Regex-and-Text-Utilities/
│   │   │   │   ├── 03-unicode-normalization-and-text-pitfalls.md
│   │   │   │   ├── 04-advanced-regular-expressions.md
│   │   │   │   ├── 05-difflib-textwrap-and-string-utilities.md
│   │   │   │   └── 09-text-binary-boundaries-and-stream-decoding.md
│   │   │   ├── SC03-Serialization-Encoding-and-Compression-Safety/
│   │   │   │   ├── 06-pickle-marshal-and-shelve-risks.md
│   │   │   │   ├── 07-base64-zlib-gzip-and-stream-compression.md
│   │   │   │   └── 10-untrusted-archives-and-decompression-resource-limits.md
│   │   │   ├── SC04-Memory-Mapped-and-Large-Binary-Files/
│   │   │   │   └── 08-mmap-and-large-binary-files.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-unicode-and-binary-record-parser.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md
│   │   └── 25-Data-Visualization-and-Notebook-Workflows/
│   │       ├── SC01-Visualization-Fundamentals-and-Chart-Libraries/
│   │       │   ├── 01-matplotlib-figure-and-axes-model.md
│   │       │   ├── 02-choosing-the-right-chart.md
│   │       │   ├── 03-seaborn-and-plotly.md
│   │       │   └── 06-figures-for-reports-and-dashboards.md
│   │       ├── SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/
│   │       │   ├── 04-jupyter-notebook-workflows.md
│   │       │   ├── 05-reproducible-notebooks-with-papermill-and-nbstripout.md
│   │       │   ├── 07-notebook-kernel-environments-and-reproducible-execution.md
│   │       │   └── 08-moving-reusable-notebook-logic-into-tested-modules.md
│   │       ├── Projects/
│   │       │   ├── 01-reproducible-data-quality-notebook.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Data-Visualization-and-Notebook-Workflows.md
│   ├── C03-Object-Oriented and Advanced Python Programming/
│   │   ├── 10-Object-Oriented-Programming-and-Data-Modelling/
│   │   │   ├── SC01-Classes-Objects-Attributes-and-Methods/
│   │   │   │   ├── 01-classes-and-objects-from-first-principles.md
│   │   │   │   ├── 02-self-instance-methods-and-init-from-first-principles.md
│   │   │   │   ├── 03-class-and-instance-attributes.md
│   │   │   │   └── 04-classmethod-staticmethod-and-alternative-constructors.md
│   │   │   ├── SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/
│   │   │   │   ├── 05-encapsulation-abstraction-and-composition.md
│   │   │   │   ├── 06-inheritance-and-polymorphism.md
│   │   │   │   └── 07-inheritance-and-super-constructor-chaining.md
│   │   │   ├── SC03-Dataclasses-Enums-and-State-Modelling/
│   │   │   │   ├── 08-dataclasses-and-data-models.md
│   │   │   │   ├── 09-dataclass-default-factory-frozen-models-and-validation-boundaries.md
│   │   │   │   ├── 10-advanced-dataclasses-and-attrs.md
│   │   │   │   └── 11-enums-and-state-machines.md
│   │   │   ├── SC04-Class-Design-Review-and-Refactoring/
│   │   │   │   └── 12-class-design-review-and-refactoring-checklist.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-inventory-domain-model.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Object-Oriented-Programming-and-Data-Modelling.md
│   │   ├── 11-Python-Typing-and-Interface-Contracts/
│   │   │   ├── SC01-Type-Annotations-Aliases-and-Generics/
│   │   │   │   ├── 01-annotations-optional-union-and-collection-types.md
│   │   │   │   ├── 02-type-aliases-and-generics-with-typevar.md
│   │   │   │   ├── 04-advanced-typing-essentials.md
│   │   │   │   └── 05-modern-generics-typeddict-and-type-parameter-syntax.md
│   │   │   ├── SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/
│   │   │   │   ├── 03-type-narrowing-overloads-and-literal-types.md
│   │   │   │   └── 11-type-variance-annotated-typeguard-and-typeis.md
│   │   │   ├── SC03-Protocols-Interfaces-and-Callable-Contracts/
│   │   │   │   ├── 06-protocols-interfaces-and-dependency-inversion.md
│   │   │   │   ├── 07-structural-vs-nominal-typing-and-protocol-test-doubles.md
│   │   │   │   └── 10-param-spec-and-typing-callable-interfaces.md
│   │   │   ├── SC04-Type-Checker-Diagnostics-and-Runtime-Validation/
│   │   │   │   ├── 08-type-checker-diagnostics-any-object-and-cast.md
│   │   │   │   └── 09-runtime-validation-vs-static-type-checking.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-typed-validation-contracts.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Python-Typing-and-Interface-Contracts.md
│   │   ├── 12-Iterators-Generators-Decorators-and-Context-Managers/
│   │   │   ├── SC01-Iteration-Generators-and-Lazy-Pipelines/
│   │   │   │   ├── 01-iterables-iterators-and-generators.md
│   │   │   │   ├── 02-generator-expressions-and-memory-tradeoffs.md
│   │   │   │   ├── 03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md
│   │   │   │   └── 08-generator-cleanup-and-exception-propagation.md
│   │   │   ├── SC02-Decorators-and-Signature-Preservation/
│   │   │   │   ├── 04-decorators.md
│   │   │   │   └── 05-decorator-functools-wraps-and-preserving-function-signatures.md
│   │   │   ├── SC03-Context-Managers-and-Resource-Composition/
│   │   │   │   ├── 06-context-managers.md
│   │   │   │   └── 07-enter-exit-contextlib-contextmanager-and-exitstack.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-lazy-log-stream-and-timing-decorator.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Iterators-Generators-Decorators-and-Context-Managers.md
│   │   └── 13-Advanced-Python-Data-Model-and-Object-Design/
│   │       ├── SC01-Object-Construction-Representation-and-Comparison/
│   │       │   ├── 01-init-new-and-object-construction.md
│   │       │   ├── 02-dunder-methods-repr-str-eq-and-hash.md
│   │       │   └── 03-rich-comparison-and-total-ordering.md
│   │       ├── SC02-Container-Numeric-and-Callable-Protocols/
│   │       │   ├── 04-container-protocols-getitem-len-iter-and-contains.md
│   │       │   ├── 05-operator-overloading-and-numeric-protocols.md
│   │       │   ├── 07-callable-objects-with-call.md
│   │       │   └── 08-abstract-base-classes-and-collections-abc.md
│   │       ├── SC03-Properties-Descriptors-and-Attribute-Lookup/
│   │       │   ├── 06-properties-and-computed-attributes.md
│   │       │   └── 11-descriptors-and-attribute-lookup-order.md
│   │       ├── SC04-Inheritance-MRO-and-Mixins/
│   │       │   ├── 09-mro-super-and-cooperative-inheritance.md
│   │       │   └── 10-mixins-and-multiple-inheritance-pitfalls.md
│   │       ├── SC05-Memory-Layout-Copying-and-Object-Lifecycle/
│   │       │   ├── 12-slots-and-memory-layout.md
│   │       │   ├── 13-copying-pickling-and-object-lifecycle-hooks.md
│   │       │   └── 14-python-object-model-and-garbage-collection.md
│   │       ├── Projects/
│   │       │   ├── 01-custom-collection-and-equality-contract.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Advanced-Python-Data-Model-and-Object-Design.md
│   ├── C04-Software Design, Architecture and Package Engineering/
│   │   ├── 08-Modules-Packages-Dependencies-and-Code-Quality/
│   │   │   ├── SC01-Modules-Imports-and-Execution/
│   │   │   │   ├── 01-imports-modules-and-main.md
│   │   │   │   ├── 02-absolute-relative-imports-module-search-path-and-circular-imports.md
│   │   │   │   └── 03-script-vs-module-execution-and-main-guard.md
│   │   │   ├── SC02-Project-Layout-Environments-and-Dependency-Management/
│   │   │   │   ├── 04-project-layout-and-package-structure.md
│   │   │   │   ├── 05-pyproject-lock-files-and-uv.md
│   │   │   │   ├── 06-dependency-management-and-semantic-versioning.md
│   │   │   │   ├── 08-venv-pip-uv-and-reproducible-install-workflows.md
│   │   │   │   └── 13-dependency-groups-extras-environment-markers-and-lockfile-standards.md
│   │   │   ├── SC03-Linting-Typing-and-Tool-Configuration/
│   │   │   │   ├── 07-ruff-formatting-and-linting.md
│   │   │   │   ├── 09-type-hints-and-type-checking.md
│   │   │   │   └── 11-pyproject-tool-config-and-basic-type-checker-setup.md
│   │   │   ├── SC04-Documentation-and-Version-Control-Habits/
│   │   │   │   ├── 10-docstrings-readmes-and-user-documentation.md
│   │   │   │   └── 12-git-commits-branches-and-small-reviewable-changes.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-reproducible-python-cli-package.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Modules-Packages-Dependencies-and-Code-Quality.md
│   │   ├── 16-Software-Design-Principles-Patterns-and-Library-API-Design/
│   │   │   ├── SC01-Design-Principles-Layers-and-Dependency-Boundaries/
│   │   │   │   ├── 01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md
│   │   │   │   ├── 02-separation-of-concerns-and-dependency-direction.md
│   │   │   │   ├── 03-separating-side-effects-from-domain-logic.md
│   │   │   │   ├── 04-dependency-boundaries-and-layered-design.md
│   │   │   │   └── 15-dependency-injection-without-overengineering.md
│   │   │   ├── SC02-Design-Patterns-Plugins-and-Registries/
│   │   │   │   ├── 05-pythonic-design-patterns-overview.md
│   │   │   │   ├── 06-creational-patterns-factory-builder-and-singleton-alternatives.md
│   │   │   │   ├── 07-structural-patterns-adapter-facade-and-proxy.md
│   │   │   │   ├── 08-behavioural-patterns-strategy-observer-and-command.md
│   │   │   │   ├── 09-plugin-and-registry-patterns.md
│   │   │   │   └── 14-anti-patterns-and-refactoring-to-patterns.md
│   │   │   ├── SC03-Public-API-Contracts-Compatibility-and-Library-Design/
│   │   │   │   ├── 10-designing-public-apis.md
│   │   │   │   ├── 11-backward-compatibility-and-deprecation-policy.md
│   │   │   │   ├── 12-error-hierarchies-for-libraries.md
│   │   │   │   ├── 13-sans-io-and-testable-library-design.md
│   │   │   │   └── 16-api-contracts-and-architecture-decision-records.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-refactor-a-plugin-based-task-runner.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   ├── roadmap-Design-Patterns-and-Library-API-Design.md
│   │   │   └── roadmap-Software-Design-Principles-Patterns-and-Library-API-Design.md
│   │   ├── 22-Packaging-Distribution-and-Publishing/
│   │   │   ├── SC01-Build-Systems-Distribution-and-Compatibility/
│   │   │   │   ├── 01-build-backends-and-pep-517.md
│   │   │   │   ├── 02-wheels-sdists-and-binary-compatibility.md
│   │   │   │   └── 12-pinning-supported-python-versions-and-dependency-constraints.md
│   │   │   ├── SC02-Entry-Points-Plugins-and-Package-Organization/
│   │   │   │   ├── 03-entry-points-and-console-scripts.md
│   │   │   │   ├── 04-plugin-architectures-with-entry-points.md
│   │   │   │   └── 08-namespace-packages-and-monorepos.md
│   │   │   ├── SC03-Publishing-Release-Automation-and-Verification/
│   │   │   │   ├── 05-publishing-to-testpypi-and-pypi.md
│   │   │   │   ├── 06-trusted-publishing-and-signed-releases.md
│   │   │   │   ├── 07-versioning-changelogs-and-release-automation.md
│   │   │   │   └── 11-build-install-smoke-test-and-release-checklist.md
│   │   │   ├── SC04-Private-Indexes-Supply-Chain-and-License-Compliance/
│   │   │   │   ├── 09-private-indexes-and-internal-packages.md
│   │   │   │   └── 10-sbom-and-license-compliance.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-and-install-a-local-wheel.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Packaging-Distribution-and-Publishing.md
│   │   └── 23-Code-Reading-Refactoring-and-Code-Review/
│   │       ├── SC01-Codebase-Reading-and-History-Investigation/
│   │       │   ├── 01-reading-unfamiliar-codebases.md
│   │       │   ├── 06-git-blame-bisect-and-history-archaeology.md
│   │       │   └── 11-reading-cpython-and-library-source.md
│   │       ├── SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/
│   │       │   ├── 02-characterization-tests-for-legacy-code.md
│   │       │   ├── 03-refactoring-catalogue.md
│   │       │   └── 04-code-smells-and-technical-debt.md
│   │       ├── SC03-Code-Review-and-Open-Source-Collaboration/
│   │       │   ├── 05-writing-and-receiving-code-review.md
│   │       │   └── 07-contributing-to-open-source-python-projects.md
│   │       ├── SC04-AI-Assisted-Coding-Verification-and-Independent-Defence/
│   │       │   ├── 08-ai-assisted-programming-prompting-and-verifying-generated-code.md
│   │       │   ├── 09-ai-generated-code-testing-security-and-licensing-review.md
│   │       │   └── 10-independent-debugging-and-explaining-every-code-change.md
│   │       ├── Projects/
│   │       │   ├── 01-legacy-code-review-and-ai-assisted-refactoring.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Code-Reading-Refactoring-and-Code-Review.md
│   ├── C05-Software Quality, Security and Production Engineering/
│   │   ├── 09-Testing-and-Systematic-Debugging/
│   │   │   ├── SC01-Test-Levels-Pytest-and-Test-Design/
│   │   │   │   ├── 01-test-levels-unit-integration-and-end-to-end.md
│   │   │   │   ├── 02-pytest-assertions-fixtures-and-parametrization.md
│   │   │   │   ├── 03-arrange-act-assert-and-test-design.md
│   │   │   │   ├── 04-boundary-invalid-and-regression-tests.md
│   │   │   │   └── 08-assertions-and-pytest-raises-for-exception-contracts.md
│   │   │   ├── SC02-Systematic-Debugging-and-Minimal-Reproduction/
│   │   │   │   ├── 05-debuggers-breakpoints-and-call-stacks.md
│   │   │   │   └── 06-tracebacks-logging-and-minimal-reproductions.md
│   │   │   ├── SC03-Test-Doubles-and-Isolated-Test-Environments/
│   │   │   │   ├── 07-mocking-and-test-doubles.md
│   │   │   │   └── 09-temporary-files-monkeypatch-and-isolated-tests.md
│   │   │   ├── SC04-Regression-First-Fixing-and-CI-Checks/
│   │   │   │   └── 10-regression-test-first-bug-fixing-and-basic-ci-checks.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-debug-and-test-a-faulty-data-transform.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Testing-and-Systematic-Debugging.md
│   │   ├── 17-Secure-Python-Coding/
│   │   │   ├── SC01-Threat-Modelling-Trust-Boundaries-and-Input-Validation/
│   │   │   │   ├── 01-untrusted-input-and-injection-risks.md
│   │   │   │   ├── 08-threat-modelling-small-python-services.md
│   │   │   │   └── 10-trust-boundaries-resource-exhaustion-and-input-size-limits.md
│   │   │   ├── SC02-Unsafe-Data-Files-Commands-and-Database-Access/
│   │   │   │   ├── 02-unsafe-deserialization.md
│   │   │   │   ├── 03-path-traversal-and-safe-file-handling.md
│   │   │   │   ├── 04-shell-and-subprocess-injection.md
│   │   │   │   └── 09-parameterized-sql-and-safe-local-database-access.md
│   │   │   ├── SC03-Secrets-Cryptography-and-Secure-Configuration/
│   │   │   │   ├── 05-secrets-tokens-and-cryptography-basics.md
│   │   │   │   └── 11-secure-configuration-and-secret-redaction-tests.md
│   │   │   ├── SC04-Network-Request-Security/
│   │   │   │   └── 06-ssrf-and-safe-http-clients.md
│   │   │   ├── SC05-Security-Scanning-and-Dependency-Supply-Chain/
│   │   │   │   ├── 07-static-analysis-with-bandit-and-pip-audit.md
│   │   │   │   └── 12-dependency-confusion-typosquatting-and-trusted-package-indexes.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-secure-file-and-command-validation-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Secure-Python-Coding.md
│   │   ├── 18-Production-Habits-for-Python-Programs/
│   │   │   ├── SC01-Configuration-Validation-and-Startup/
│   │   │   │   ├── 01-configuration-and-env-files.md
│   │   │   │   ├── 03-validation-errors-and-exit-codes.md
│   │   │   │   └── 12-configuration-precedence-and-validated-startup.md
│   │   │   ├── SC02-Logging-Observability-and-Metrics/
│   │   │   │   ├── 02-safe-and-useful-logging.md
│   │   │   │   └── 10-structured-logs-correlation-ids-and-basic-metrics.md
│   │   │   ├── SC03-Idempotency-Safe-Writes-Retries-and-Recovery/
│   │   │   │   ├── 04-idempotency-and-repeatable-jobs.md
│   │   │   │   ├── 05-safe-file-writes.md
│   │   │   │   ├── 09-bounded-retries-timeouts-backoff-and-jitter.md
│   │   │   │   └── 11-graceful-shutdown-and-recovery-from-partial-failure.md
│   │   │   ├── SC04-Performance-Dependencies-and-Release-Operations/
│   │   │   │   ├── 06-profiling-and-measuring-before-optimizing.md
│   │   │   │   ├── 07-dependency-upgrades-and-supply-chain-awareness.md
│   │   │   │   └── 08-readmes-runbooks-and-release-basics.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-idempotent-batch-job-with-runbook.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Production-Habits-for-Python-Programs.md
│   │   └── 20-Advanced-Testing-and-Test-Architecture/
│   │       ├── SC01-Coverage-Mutation-and-Test-Effectiveness/
│   │       │   ├── 01-coverage-line-branch-and-what-it-really-means.md
│   │       │   └── 02-mutation-testing.md
│   │       ├── SC02-Pytest-Architecture-Snapshots-and-Isolation/
│   │       │   ├── 03-pytest-plugins-hooks-and-conftest-architecture.md
│   │       │   ├── 04-snapshot-and-golden-file-testing.md
│   │       │   └── 05-flaky-tests-and-test-isolation.md
│   │       ├── SC03-CLI-Time-Randomness-and-Concurrency-Testing/
│   │       │   ├── 06-testing-cli-and-subprocess-programs.md
│   │       │   └── 07-testing-time-randomness-and-concurrency.md
│   │       ├── SC04-Fuzzing-Properties-and-Contract-Testing/
│   │       │   ├── 09-fuzzing-basics.md
│   │       │   ├── 10-property-based-testing-with-hypothesis-and-invariants.md
│   │       │   └── 11-contract-tests-and-deterministic-fixture-data.md
│   │       ├── SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/
│   │       │   ├── 08-test-matrices-with-tox-and-nox.md
│   │       │   └── 12-ci-quality-gates-test-reports-and-failure-triage.md
│   │       ├── Projects/
│   │       │   ├── 01-regression-property-and-failure-test-suite.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Advanced-Testing-and-Test-Architecture.md
│   ├── C06-Concurrency, Parallelism and Performance Engineering/
│   │   ├── 19-Concurrency-Parallelism-and-Asynchronous-Python/
│   │   │   ├── SC01-Concurrency-Models-and-Runtime-Constraints/
│   │   │   │   ├── 01-concurrency-vocabulary.md
│   │   │   │   ├── 02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md
│   │   │   │   └── 14-gil-free-threaded-python-and-version-dependent-behaviour.md
│   │   │   ├── SC02-Threads-Processes-Executors-and-Start-Methods/
│   │   │   │   ├── 03-threading-threadpoolexecutor-futures-and-exception-propagation.md
│   │   │   │   ├── 04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md
│   │   │   │   └── 16-multiprocessing-start-methods-fork-spawn-and-forkserver.md
│   │   │   ├── SC03-Synchronization-Queues-and-Backpressure/
│   │   │   │   ├── 05-race-conditions-locks-deadlocks-and-thread-safety.md
│   │   │   │   └── 06-queues-producer-consumer-patterns-and-backpressure.md
│   │   │   ├── SC04-Asyncio-Coroutines-and-Structured-Concurrency/
│   │   │   │   ├── 07-asyncio-event-loop-coroutines-tasks-and-futures.md
│   │   │   │   ├── 08-async-await-and-avoiding-blocking-the-event-loop.md
│   │   │   │   ├── 09-taskgroups-cancellation-timeouts-and-structured-concurrency.md
│   │   │   │   └── 10-exception-groups-and-except-star.md
│   │   │   ├── SC05-Bounded-Async-IO-and-Resource-Lifecycle/
│   │   │   │   ├── 11-async-queues-semaphores-and-bounded-concurrency.md
│   │   │   │   ├── 12-async-iterators-generators-and-context-managers.md
│   │   │   │   ├── 13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md
│   │   │   │   └── 15-concurrency-shutdown-cancellation-and-resource-leak-tests.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-bounded-concurrent-job-runner.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Concurrency-Parallelism-and-Asynchronous-Python.md
│   │   └── 21-Profiling-Memory-and-Runtime-Performance/
│   │       ├── SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/
│   │       │   ├── 01-cprofile-pstats-and-flame-graphs.md
│   │       │   ├── 02-sampling-profilers-with-py-spy.md
│   │       │   ├── 03-timeit-and-microbenchmark-pitfalls.md
│   │       │   └── 10-baseline-measurement-and-end-to-end-performance-regression.md
│   │       ├── SC02-Memory-Allocation-Garbage-Collection-and-Streaming/
│   │       │   ├── 04-tracemalloc-and-memory-leak-hunting.md
│   │       │   ├── 05-memray-and-allocation-analysis.md
│   │       │   ├── 06-garbage-collector-tuning-and-reference-cycles.md
│   │       │   └── 11-memory-vs-throughput-tradeoffs-for-streaming-data.md
│   │       ├── SC03-Runtime-Optimization-and-Native-Code-Integration/
│   │       │   ├── 07-cpython-performance-idioms.md
│   │       │   ├── 08-ctypes-and-cffi-for-native-code.md
│   │       │   └── 09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md
│   │       ├── Projects/
│   │       │   ├── 01-profile-and-optimize-a-streaming-parser.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Profiling-Memory-and-Runtime-Performance.md
│   ├── C07-Advanced Python Language and Runtime Engineering/
│   │   ├── 24-Modern-Python-Language-Features-and-Version-Compatibility/
│   │   │   ├── SC01-Modern-String-Features-and-Deprecation-Awareness/
│   │   │   │   ├── 01-f-string-internals-and-template-strings.md
│   │   │   │   └── 02-the-warnings-module-and-deprecations.md
│   │   │   ├── SC02-Version-Feature-and-Runtime-Compatibility/
│   │   │   │   ├── 03-python-version-differences-and-supported-release-matrix.md
│   │   │   │   ├── 04-feature-availability-and-version-specific-syntax-checks.md
│   │   │   │   └── 05-supported-runtime-and-library-compatibility-matrix.md
│   │   │   ├── SC03-Migration-and-Backward-Compatibility-Testing/
│   │   │   │   └── 06-migration-with-deprecation-tests-and-backward-compatibility.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-python-version-migration-and-compatibility-check.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   ├── roadmap-Modern-Python-Language-Features-and-Version-Compatibility.md
│   │   │   └── roadmap-Modern-Python-Language-Features.md
│   │   ├── 26-Metaprogramming-and-Dynamic-Python/
│   │   │   ├── SC01-Introspection-and-Dynamic-Attributes/
│   │   │   │   ├── 01-introspection-with-inspect-and-dir.md
│   │   │   │   └── 02-getattr-setattr-and-dynamic-attribute-access.md
│   │   │   ├── SC02-Decorators-Class-Factories-and-Registries/
│   │   │   │   ├── 03-parametrized-and-class-based-decorators.md
│   │   │   │   ├── 04-class-decorators-and-class-factories.md
│   │   │   │   └── 05-init-subclass-and-subclass-registries.md
│   │   │   ├── SC03-Dynamic-Class-Creation-and-Metaclasses/
│   │   │   │   ├── 06-type-and-dynamic-class-creation.md
│   │   │   │   └── 07-metaclasses.md
│   │   │   ├── SC04-AST-Code-Generation-and-Safe-Declarative-Design/
│   │   │   │   ├── 08-ast-and-code-generation-basics.md
│   │   │   │   ├── 09-eval-exec-and-their-risks.md
│   │   │   │   ├── 10-designing-declarative-apis-and-mini-dsls.md
│   │   │   │   └── 11-prefer-explicit-registries-over-unnecessary-metaprogramming.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-explicit-registry-and-declarative-api-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Metaprogramming-and-Dynamic-Python.md
│   │   └── 27-CPython-Internals-and-Runtime-Behaviour/
│   │       ├── SC01-Compilation-Bytecode-and-Interpreter-Execution/
│   │       │   ├── 01-source-to-bytecode-pipeline.md
│   │       │   ├── 02-reading-bytecode-with-dis.md
│   │       │   ├── 03-frames-call-stack-and-the-evaluation-loop.md
│   │       │   └── 07-specializing-interpreter-and-jit.md
│   │       ├── SC02-Import-System-and-Runtime-Introspection/
│   │       │   ├── 04-import-system-finders-loaders-and-sys-modules.md
│   │       │   └── 08-sys-os-and-runtime-introspection.md
│   │       ├── SC03-Memory-Allocation-GIL-and-Subinterpreters/
│   │       │   ├── 05-memory-allocator-and-small-object-optimizations.md
│   │       │   └── 06-gil-internals-and-subinterpreters.md
│   │       ├── SC04-Runtime-Debugging-Monitoring-and-Tracing/
│   │       │   ├── 09-post-mortem-and-remote-attach-debugging.md
│   │       │   └── 10-sys-monitoring-and-tracing-hooks.md
│   │       ├── SC05-Implementation-Guarantees-and-Version-Specific-Builds/
│   │       │   ├── 11-cpython-vs-language-guarantees-and-other-implementations.md
│   │       │   └── 12-version-specific-runtime-features-and-optional-builds.md
│   │       ├── Projects/
│   │       │   ├── 01-bytecode-and-runtime-profiling-lab.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── practice-questions.md
│   │       └── roadmap-CPython-Internals-and-Runtime-Behaviour.md
│   └── README.md
├── 02-Data Structures & Algorithms/
│   ├── 00-Shared_Standards_and_Templates/
│   │   ├── README.md
│   │   ├── algorithm-template-and-correctness-proof-template.md
│   │   ├── applied-algorithm-benchmark-template.md
│   │   ├── brute-force-oracle-and-differential-testing-template.md
│   │   ├── complexity-and-constraint-analysis-template.md
│   │   ├── interview-mock-scorecard-template.md
│   │   ├── lesson-teaching-and-practice-standard.md
│   │   ├── online-assessment-review-template.md
│   │   ├── original-to-redesigned-migration-register.md
│   │   ├── pattern-recognition-and-counterexample-template.md
│   │   ├── problem-record-and-source-attribution-template.md
│   │   ├── python-reference-implementation-and-test-template.md
│   │   ├── readiness-rubric-and-remediation-template.md
│   │   ├── role-specific-preparation-template.md
│   │   └── spaced-repetition-and-error-log-template.md
│   ├── C01-Algorithmic Foundations and Problem-Solving/
│   │   ├── 00-Stage-3-Overview/
│   │   │   ├── SC01-Learning-Prerequisites-and-Progress/
│   │   │   │   ├── core-advanced-and-specialist-track-map.md
│   │   │   │   ├── discrete-mathematics-prerequisite-and-readiness-check.md
│   │   │   │   ├── learning-plan.md
│   │   │   │   ├── progress-tracker-and-readiness-checklist.md
│   │   │   │   └── stage-prerequisites-and-learning-objectives.md
│   │   │   ├── SC02-Topic-Patterns-Practice-and-Role-References/
│   │   │   │   ├── dsa-topic-map-and-interview-coverage.md
│   │   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   │   ├── pattern-index.md
│   │   │   │   ├── practice-bank-manifest.md
│   │   │   │   └── role-wise-dsa-relevance-map.md
│   │   │   ├── PROMPT-Stage-3-Overview.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-algorithm-toolkit-and-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   └── practice-questions.md
│   │   ├── 01-Complexity-and-Big-O/
│   │   │   ├── SC01-Algorithm-Foundations-and-Asymptotic-Notation/
│   │   │   │   ├── 01-what-an-algorithm-is.md
│   │   │   │   ├── 02-counting-steps-and-growth.md
│   │   │   │   ├── 03-big-o-notation.md
│   │   │   │   ├── 04-time-vs-space-complexity.md
│   │   │   │   └── 05-big-theta-and-big-omega-bounds.md
│   │   │   ├── SC02-Case-Analysis-Amortization-and-Cost-Models/
│   │   │   │   ├── 06-best-average-and-worst-case-analysis.md
│   │   │   │   ├── 07-amortized-analysis.md
│   │   │   │   └── 15-input-size-cost-models-and-bit-complexity.md
│   │   │   ├── SC03-Loop-Recursion-and-Output-Sensitive-Analysis/
│   │   │   │   ├── 08-complexity-analysis-of-loops-and-recursion.md
│   │   │   │   ├── 09-nested-dependent-loops-and-logarithmic-growth.md
│   │   │   │   ├── 10-recursion-stack-and-output-sensitive-complexity.md
│   │   │   │   └── 11-comparing-algorithmic-complexities.md
│   │   │   ├── SC04-Empirical-Performance-and-Constraint-Budgets/
│   │   │   │   ├── 12-measuring-real-performance-in-python.md
│   │   │   │   ├── 13-constraint-driven-complexity-budgets-and-python-overheads.md
│   │   │   │   └── 14-time-limit-exceeded-vs-memory-limit-exceeded.md
│   │   │   ├── SC05-Computability-and-Algorithmic-Limits/
│   │   │   │   └── 16-computability-decidability-and-halting-problem-intuition.md
│   │   │   ├── PROMPT-Complexity-and-Big-O.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-benchmark-python-collections.md
│   │   │   │   ├── 02-constraint-budget-and-complexity-audit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 02-Coding-Interview-Method-and-Correctness/
│   │   │   ├── SC01-Problem-Framing-Communication-and-Examples/
│   │   │   │   ├── 01-structured-problem-solving-framework.md
│   │   │   │   ├── 02-clarifying-requirements-and-constraints.md
│   │   │   │   ├── 03-communicating-while-coding.md
│   │   │   │   └── 04-constructing-examples-and-counterexamples.md
│   │   │   ├── SC02-Baseline-Optimization-and-Bottleneck-Analysis/
│   │   │   │   ├── 05-brute-force-to-optimized-solution.md
│   │   │   │   └── 06-bottleneck-analysis-and-reusing-computation.md
│   │   │   ├── SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/
│   │   │   │   ├── 07-invariants-and-proof-driven-problem-solving.md
│   │   │   │   ├── 08-loop-invariants-and-termination.md
│   │   │   │   ├── 09-induction-and-recursive-correctness.md
│   │   │   │   ├── 10-exchange-arguments-and-greedy-counterexamples.md
│   │   │   │   └── 11-state-definition-and-proof-obligations.md
│   │   │   ├── SC04-Complexity-Testing-and-Debugging/
│   │   │   │   ├── 12-explaining-time-and-space-complexity.md
│   │   │   │   ├── 13-testing-and-edge-cases.md
│   │   │   │   └── 14-debugging-under-interview-conditions.md
│   │   │   ├── SC05-Interview-Recovery-and-Readiness/
│   │   │   │   ├── 15-how-to-ask-for-and-use-interviewer-hints.md
│   │   │   │   ├── 16-partial-solutions-and-recovering-when-stuck.md
│   │   │   │   └── 17-interview-readiness-rubric.md
│   │   │   ├── PROMPT-Coding-Interview-Method-and-Correctness.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-timed-mock-interview-scorecard.md
│   │   │   │   ├── 02-baseline-interview-and-correctness-review.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 03-Python-Interview-Coding-Toolkit/
│   │       ├── SC01-Python-Collections-Iteration-and-Sorting/
│   │       │   ├── 01-python-list-dict-set-tuple-and-operation-costs.md
│   │       │   ├── 02-enumerate-zip-range-and-unpacking.md
│   │       │   ├── 03-sorting-with-key-and-stability.md
│   │       │   └── 04-counter-defaultdict-and-dict-get.md
│   │       ├── SC02-Queues-Heaps-and-Ordered-Search/
│   │       │   ├── 05-deque-and-queue-operation-costs.md
│   │       │   ├── 06-heapq-priority-tuples-and-tie-breakers.md
│   │       │   └── 07-bisect-left-right-and-insertion-costs.md
│   │       ├── SC03-Combinatorics-Memoization-and-Numeric-Utilities/
│   │       │   ├── 08-itertools-combinations-and-permutations.md
│   │       │   ├── 09-functools-cache-lru-cache-and-state-hashability.md
│   │       │   └── 10-math-gcd-isqrt-inf-and-integer-arithmetic.md
│   │       ├── SC04-Recursion-Mutation-and-Integer-Semantics/
│   │       │   ├── 11-recursion-depth-and-iterative-alternatives.md
│   │       │   ├── 12-slicing-copying-aliasing-and-mutation-costs.md
│   │       │   └── 13-integer-bitwise-semantics-and-negative-values.md
│   │       ├── SC05-Environment-Contracts-and-Test-Harnesses/
│   │       │   ├── 14-python-version-and-standard-library-availability.md
│   │       │   ├── 15-interview-function-signatures-and-node-classes.md
│   │       │   └── 16-input-parsing-output-and-minimal-local-test-harness.md
│   │       ├── PROMPT-Python-Interview-Coding-Toolkit.md
│   │       ├── Projects/
│   │       │   ├── 01-python-dsa-template-and-test-harness.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C02-Sequence, Search, Sorting and Range Patterns/
│   │   ├── 04-Arrays-Strings-and-Hashing/
│   │   │   ├── SC01-Sequence-Representation-and-Hash-Table-Fundamentals/
│   │   │   │   ├── 01-arrays-and-dynamic-arrays.md
│   │   │   │   ├── 02-strings-and-immutability.md
│   │   │   │   ├── 03-hash-tables-internals.md
│   │   │   │   └── 04-hashing-collisions-and-performance-tradeoffs.md
│   │   │   ├── SC02-Hash-Based-Lookup-Frequency-and-Deduplication/
│   │   │   │   ├── 05-hash-map-and-set-patterns.md
│   │   │   │   ├── 06-frequency-counting-patterns.md
│   │   │   │   ├── 10-complement-lookup-two-sum-and-pair-counting.md
│   │   │   │   ├── 11-anagrams-and-frequency-signatures.md
│   │   │   │   └── 12-set-membership-deduplication-and-longest-consecutive-sequence.md
│   │   │   ├── SC03-String-and-Sequence-Problem-Semantics/
│   │   │   │   ├── 07-string-manipulation-and-patterns.md
│   │   │   │   ├── 08-subarrays-substrings-and-subsequences.md
│   │   │   │   ├── 09-linear-search-and-linear-scan-invariants.md
│   │   │   │   └── 19-subarray-vs-subsequence-vs-subset-and-counterexamples.md
│   │   │   ├── SC04-In-Place-Compaction-Placement-and-Partitioning/
│   │   │   │   ├── 13-in-place-array-compaction-and-stable-removal.md
│   │   │   │   ├── 14-cyclic-sort-style-index-placement.md
│   │   │   │   ├── 15-in-place-marking-and-missing-duplicate-values.md
│   │   │   │   └── 17-dutch-national-flag-and-in-place-partitioning.md
│   │   │   ├── SC05-Majority-Voting-and-Maximum-Subarray/
│   │   │   │   ├── 16-boyer-moore-voting-and-majority-element.md
│   │   │   │   └── 18-kadane-and-maximum-subarray-patterns.md
│   │   │   ├── PROMPT-Arrays-Strings-and-Hashing.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-hash-map-from-scratch.md
│   │   │   │   ├── 02-array-and-string-problem-toolkit.md
│   │   │   │   ├── 03-in-place-array-and-hashing-pattern-drill.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 05-Prefix-Suffix-and-Cumulative-Patterns/
│   │   │   ├── SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/
│   │   │   │   ├── 01-prefix-sums.md
│   │   │   │   ├── 02-prefix-suffix-and-cumulative-patterns.md
│   │   │   │   └── 10-zero-based-half-open-range-boundaries.md
│   │   │   ├── SC02-Prefix-Hashing-Modular-and-XOR-Counting/
│   │   │   │   ├── 03-prefix-sum-with-hash-map-and-subarray-counts.md
│   │   │   │   ├── 04-prefix-remainder-and-divisible-subarrays.md
│   │   │   │   └── 05-prefix-xor-and-xor-subarrays.md
│   │   │   ├── SC03-Products-and-Running-Extrema/
│   │   │   │   ├── 06-prefix-suffix-products-without-division.md
│   │   │   │   └── 07-running-minimum-maximum-and-best-difference.md
│   │   │   ├── SC04-Difference-Arrays-and-Cumulative-Frequency/
│   │   │   │   ├── 08-difference-arrays-for-basic-range-updates.md
│   │   │   │   └── 09-cumulative-frequency-and-range-counting.md
│   │   │   ├── PROMPT-Prefix-Suffix-and-Cumulative-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-prefix-sum-and-subarray-oracle.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 06-Two-Pointers-and-Fast-Slow-Patterns/
│   │   │   ├── SC01-Pointer-Fundamentals-and-Movement-Invariants/
│   │   │   │   ├── 01-two-pointers.md
│   │   │   │   ├── 02-opposite-direction-pointers-and-sorted-pair-search.md
│   │   │   │   ├── 03-same-direction-pointers-and-in-place-compaction.md
│   │   │   │   └── 10-pointer-movement-invariants-and-failure-cases.md
│   │   │   ├── SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/
│   │   │   │   ├── 04-three-sum-k-sum-and-duplicate-skipping.md
│   │   │   │   ├── 05-merging-and-intersection-of-sorted-sequences.md
│   │   │   │   ├── 06-partitioning-and-dutch-national-flag-application.md
│   │   │   │   └── 09-sorting-and-searching-combinations.md
│   │   │   ├── SC03-Fast-Slow-Pointers-and-Cycle-Detection/
│   │   │   │   ├── 07-fast-and-slow-pointers.md
│   │   │   │   └── 08-floyd-cycle-detection-on-functional-graphs.md
│   │   │   ├── PROMPT-Two-Pointers-and-Fast-Slow-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-two-pointer-pattern-library.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 07-Sliding-Window-and-Contiguous-Range-Patterns/
│   │   │   ├── SC01-Fixed-and-Variable-Window-Fundamentals/
│   │   │   │   ├── 01-sliding-window.md
│   │   │   │   ├── 02-fixed-window-running-aggregate.md
│   │   │   │   └── 03-variable-window-validity-and-shrinking.md
│   │   │   ├── SC02-Frequency-Coverage-and-Window-Counting/
│   │   │   │   ├── 04-frequency-map-window-and-distinct-elements.md
│   │   │   │   ├── 05-minimum-window-coverage-pattern.md
│   │   │   │   ├── 06-at-most-k-to-exactly-k-counting.md
│   │   │   │   └── 07-longest-shortest-and-counting-windows.md
│   │   │   ├── SC03-Advanced-Windows-Counterexamples-and-Deques/
│   │   │   │   ├── 08-advanced-two-pointers-and-sliding-window.md
│   │   │   │   ├── 09-negative-values-and-nonmonotone-window-counterexamples.md
│   │   │   │   └── 10-monotonic-deque-window-preview-with-module-12.md
│   │   │   ├── PROMPT-Sliding-Window-and-Contiguous-Range-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-log-window-analyzer.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 08-Binary-Search-and-Monotone-Feasibility/
│   │   │   ├── SC01-Binary-Search-Templates-Boundaries-and-Invariants/
│   │   │   │   ├── 01-binary-search.md
│   │   │   │   ├── 02-closed-and-half-open-binary-search-templates.md
│   │   │   │   ├── 03-lower-bound-upper-bound-first-and-last-occurrence.md
│   │   │   │   ├── 04-duplicates-and-insertion-position.md
│   │   │   │   └── 08-invariants-and-search-space-reduction.md
│   │   │   ├── SC02-Structured-Search-Rotations-Peaks-and-Matrices/
│   │   │   │   ├── 05-search-in-rotated-sorted-arrays-with-and-without-duplicates.md
│   │   │   │   ├── 06-peak-finding-and-mountain-array-search.md
│   │   │   │   └── 07-search-in-sorted-matrices.md
│   │   │   ├── SC03-Monotone-Answer-Search-and-Feasibility/
│   │   │   │   ├── 09-binary-search-on-the-answer.md
│   │   │   │   ├── 10-monotonicity-and-binary-search-on-the-answer.md
│   │   │   │   └── 11-constructing-monotone-predicates-and-feasibility-checks.md
│   │   │   ├── SC04-Precision-Termination-and-Boundary-Pitfalls/
│   │   │   │   ├── 12-integer-vs-real-valued-search-and-precision.md
│   │   │   │   └── 13-pitfalls-overflow-midpoint-off-by-one-and-infinite-loops.md
│   │   │   ├── PROMPT-Binary-Search-and-Monotone-Feasibility.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-search-and-window-pattern-library.md
│   │   │   │   ├── 02-binary-search-boundary-and-feasibility-test-suite.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 10-Sorting-Selection-and-Partitioning/
│   │   │   ├── SC01-Sorting-Fundamentals-Stability-and-Complexity/
│   │   │   │   ├── 01-sorting-algorithms.md
│   │   │   │   ├── 02-insertion-selection-bubble-and-stability-tradeoffs.md
│   │   │   │   ├── 03-stable-in-place-and-adaptive-sorting.md
│   │   │   │   └── 13-comparison-sort-lower-bound-and-when-noncomparison-sorts-apply.md
│   │   │   ├── SC02-Merge-Quicksort-and-Partition-Invariants/
│   │   │   │   ├── 04-merge-sort-and-quick-sort.md
│   │   │   │   ├── 05-merge-and-partition-loop-invariants.md
│   │   │   │   ├── 06-randomized-pivots-and-quicksort-worst-case.md
│   │   │   │   └── 14-inversion-counting-with-merge-sort.md
│   │   │   ├── SC03-Selection-and-Top-K/
│   │   │   │   ├── 07-selection-algorithms-and-quickselect.md
│   │   │   │   └── 08-quickselect-for-kth-and-top-k.md
│   │   │   ├── SC04-Noncomparison-Sorting-and-Frequency-Patterns/
│   │   │   │   ├── 09-counting-radix-and-bucket-sort.md
│   │   │   │   └── 10-non-comparison-sorting-and-top-k-frequent-patterns.md
│   │   │   ├── SC05-Python-Sorting-and-Heap-Based-Sorting/
│   │   │   │   ├── 11-sorting-in-python-timsort-and-custom-comparators.md
│   │   │   │   ├── 12-custom-key-multikey-sort-and-sort-then-scan.md
│   │   │   │   └── 15-heapsort-and-in-place-heap-based-sorting.md
│   │   │   ├── PROMPT-Sorting-Selection-and-Partitioning.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-sorting-benchmark.md
│   │   │   │   ├── 02-sorting-and-selection-differential-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 13-Matrices-Grids-and-Simulation/
│   │   │   ├── SC01-Matrix-Representation-and-Traversal/
│   │   │   │   ├── 01-multidimensional-arrays-and-matrices.md
│   │   │   │   ├── 02-row-column-diagonal-and-boundary-traversal.md
│   │   │   │   └── 04-spiral-and-layer-by-layer-traversal.md
│   │   │   ├── SC02-In-Place-Matrix-Transformations-and-Marking/
│   │   │   │   ├── 03-matrix-transpose-and-in-place-rotation.md
│   │   │   │   └── 05-in-place-matrix-marking-and-set-zeroes.md
│   │   │   ├── SC03-Grid-Aggregation-Neighborhoods-and-Simulation/
│   │   │   │   ├── 06-two-dimensional-prefix-sums-and-difference-arrays.md
│   │   │   │   ├── 07-matrix-neighbor-coordinates-and-boundary-checking.md
│   │   │   │   └── 08-grid-simulation-and-synchronous-vs-in-place-updates.md
│   │   │   ├── SC04-Sparse-Matrix-Representation/
│   │   │   │   └── 09-sparse-matrix-coo-csr-csc-representation-intuition.md
│   │   │   ├── PROMPT-Matrices-Grids-and-Simulation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-matrix-and-grid-simulation-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 14-Intervals-Sweep-Line-and-Ordered-Collections/
│   │       ├── SC01-Interval-Semantics-Merging-and-Set-Operations/
│   │       │   ├── 01-interval-based-problem-patterns.md
│   │       │   ├── 02-merge-intervals-and-interval-optimization.md
│   │       │   ├── 03-interval-insertion-intersection-and-complement.md
│   │       │   └── 04-closed-vs-half-open-intervals-and-tie-breaking.md
│   │       ├── SC02-Sweep-Line-Events-and-Resource-Allocation/
│   │       │   ├── 05-intervals-and-sweep-line-algorithms.md
│   │       │   ├── 06-event-sweep-and-active-interval-counts.md
│   │       │   └── 07-meeting-room-and-resource-allocation-problems.md
│   │       ├── SC03-Coordinate-Compression-and-Ordered-Collections/
│   │       │   ├── 08-coordinate-compression.md
│   │       │   ├── 09-ordered-maps-sets-multisets-and-rank-queries.md
│   │       │   └── 10-python-bisect-costs-and-balanced-tree-alternatives.md
│   │       ├── SC04-Greedy-Interval-Selection-Preview/
│   │       │   └── 11-interval-greedy-selection-preview-with-module-20.md
│   │       ├── PROMPT-Intervals-Sweep-Line-and-Ordered-Collections.md
│   │       ├── Projects/
│   │       │   ├── 01-interval-sweep-and-room-allocation-lab.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C03-Abstract and Advanced Data Structures/
│   │   ├── 11-Linked-Lists-and-Pointer-Manipulation/
│   │   │   ├── SC01-List-Representation-Sentinels-and-Operations/
│   │   │   │   ├── 01-singly-and-doubly-linked-lists.md
│   │   │   │   ├── 02-node-references-and-singly-doubly-circular-list-operations.md
│   │   │   │   └── 03-dummy-head-sentinels-and-boundary-safe-insertion-removal.md
│   │   │   ├── SC02-Reversal-and-Sublist-Transformations/
│   │   │   │   ├── 04-in-place-iterative-and-recursive-list-reversal.md
│   │   │   │   └── 05-reverse-sublist-and-k-group-reversal.md
│   │   │   ├── SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/
│   │   │   │   ├── 06-fast-and-slow-pointer-linked-list-problems.md
│   │   │   │   ├── 07-cycle-entry-and-cycle-length.md
│   │   │   │   └── 08-middle-node-and-nth-from-end.md
│   │   │   ├── SC04-Merging-Identity-and-Structural-Restoration/
│   │   │   │   ├── 09-merge-two-sorted-lists-and-k-way-merge-preview.md
│   │   │   │   ├── 10-intersection-by-node-identity.md
│   │   │   │   └── 11-palindrome-list-and-restore-original-structure.md
│   │   │   ├── SC05-Copying-Reordering-Partitioning-and-Circular-Lists/
│   │   │   │   ├── 12-copy-list-with-random-pointer.md
│   │   │   │   ├── 13-reorder-and-partition-linked-lists.md
│   │   │   │   └── 14-circular-linked-list-traversal-and-josephus-intuition.md
│   │   │   ├── PROMPT-Linked-Lists-and-Pointer-Manipulation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-linked-list-implementation-and-pointer-invariant-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 12-Stacks-Queues-Deques-and-Monotonic-Structures/
│   │   │   ├── SC01-Stack-Queue-Deque-and-Augmented-Structures/
│   │   │   │   ├── 01-stacks.md
│   │   │   │   ├── 02-queues-and-deques.md
│   │   │   │   ├── 03-circular-queues-and-ring-buffers.md
│   │   │   │   ├── 04-queue-using-stacks-and-stack-using-queues.md
│   │   │   │   └── 05-min-stack-and-augmented-stacks.md
│   │   │   ├── SC02-Expression-Parsing-and-Stack-String-Processing/
│   │   │   │   ├── 06-expression-parsing-and-balanced-delimiters.md
│   │   │   │   ├── 07-expression-evaluation-infix-postfix-and-basic-parser.md
│   │   │   │   └── 15-stack-based-string-reduction-and-nested-decoding.md
│   │   │   ├── SC03-Monotonic-Stacks-and-Range-Extrema/
│   │   │   │   ├── 08-monotonic-stack.md
│   │   │   │   ├── 09-increasing-vs-decreasing-monotonic-stacks.md
│   │   │   │   ├── 10-next-greater-smaller-and-previous-element-patterns.md
│   │   │   │   ├── 11-daily-temperatures-stock-span-and-circular-next-greater.md
│   │   │   │   └── 12-largest-rectangle-in-histogram-and-maximal-rectangle.md
│   │   │   ├── SC04-Monotonic-Queues-Window-Extrema-and-Amortization/
│   │   │   │   ├── 13-monotonic-queues.md
│   │   │   │   ├── 14-sliding-window-maximum-and-minimum-with-monotonic-deque.md
│   │   │   │   └── 16-amortized-analysis-of-monotonic-structures.md
│   │   │   ├── PROMPT-Stacks-Queues-Deques-and-Monotonic-Structures.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-stack-queue-and-deque-toolkit.md
│   │   │   │   ├── 02-monotonic-stack-and-deque-brute-force-oracle.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 15-Trees-Binary-Search-Trees-and-Traversal-Patterns/
│   │   │   ├── SC01-Tree-Representation-and-Traversal-Fundamentals/
│   │   │   │   ├── 01-tree-terminology.md
│   │   │   │   ├── 02-binary-tree-node-representation-and-structural-invariants.md
│   │   │   │   ├── 03-tree-traversals.md
│   │   │   │   ├── 04-preorder-inorder-postorder-recursive-and-iterative.md
│   │   │   │   ├── 05-recursive-and-iterative-tree-problems.md
│   │   │   │   └── 06-level-order-and-zigzag-bfs.md
│   │   │   ├── SC02-Path-Subtree-and-Structural-Properties/
│   │   │   │   ├── 07-root-to-leaf-paths-and-path-sums.md
│   │   │   │   ├── 08-tree-height-depth-diameter-and-balance.md
│   │   │   │   └── 09-subtree-aggregation-and-postorder-return-values.md
│   │   │   ├── SC03-Tree-Views-and-Boundaries/
│   │   │   │   ├── 10-tree-views-boundaries-and-vertical-order.md
│   │   │   │   └── 11-binary-tree-views-and-tree-properties.md
│   │   │   ├── SC04-BST-Operations-Order-and-Balancing/
│   │   │   │   ├── 12-binary-search-trees.md
│   │   │   │   ├── 13-binary-search-tree-validation-and-operations.md
│   │   │   │   ├── 14-bst-kth-smallest-and-inorder-ordering.md
│   │   │   │   └── 18-balanced-trees-intuition.md
│   │   │   ├── SC05-Ancestor-Queries-Reconstruction-and-Serialization/
│   │   │   │   ├── 15-lowest-common-ancestor.md
│   │   │   │   ├── 16-reconstructing-trees-from-traversal-sequences.md
│   │   │   │   └── 17-serialization-and-deserialization-of-trees.md
│   │   │   ├── SC06-Recursive-State-and-Correctness-Pitfalls/
│   │   │   │   └── 19-tree-recursion-global-state-pitfalls.md
│   │   │   ├── PROMPT-Trees-Binary-Search-Trees-and-Traversal-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-binary-tree-algorithm-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 16-Tries-Prefix-Trees-and-Compressed-Tries/
│   │   │   ├── SC01-Trie-Representation-Operations-and-Prefix-Applications/
│   │   │   │   ├── 01-tries-and-prefix-search.md
│   │   │   │   ├── 02-trie-insertion-deletion-and-prefix-counting.md
│   │   │   │   └── 03-autocomplete-and-longest-prefix-matching.md
│   │   │   ├── SC02-Trie-Variants-Compression-and-Search-Integration/
│   │   │   │   ├── 04-trie-variants-wildcard-and-xor-tries.md
│   │   │   │   ├── 05-compressed-tries-radix-trees-and-memory-tradeoffs.md
│   │   │   │   └── 06-trie-plus-backtracking-word-search.md
│   │   │   ├── PROMPT-Tries-Prefix-Trees-and-Compressed-Tries.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-autocomplete-with-a-trie.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 17-Heaps-Priority-Queues-and-Data-Structure-Design/
│   │   │   ├── SC01-Heap-Fundamentals-and-Priority-Queue-Operations/
│   │   │   │   ├── 01-heap-structure.md
│   │   │   │   ├── 02-heapq-in-python.md
│   │   │   │   └── 03-min-max-heaps-and-heapify-cost.md
│   │   │   ├── SC02-Top-K-Merging-Medians-and-Heap-Selection/
│   │   │   │   ├── 04-top-k-problems.md
│   │   │   │   ├── 05-merging-sorted-streams.md
│   │   │   │   ├── 06-k-way-merge-sorted-linked-lists-and-streams.md
│   │   │   │   ├── 07-two-heaps-and-running-medians.md
│   │   │   │   └── 09-heap-based-search-and-selection.md
│   │   │   ├── SC03-Priority-Scheduling-and-Advanced-Heap-Design/
│   │   │   │   ├── 08-scheduling-with-priority-queues.md
│   │   │   │   ├── 10-priority-queue-design-tradeoffs.md
│   │   │   │   ├── 11-lazy-deletion-and-stale-heap-entries.md
│   │   │   │   ├── 12-tournament-trees-and-k-way-selection.md
│   │   │   │   └── 13-indexed-priority-queues-and-decrease-key.md
│   │   │   ├── SC04-Composite-Structures-Caches-and-Randomized-Sets/
│   │   │   │   ├── 14-designing-data-structures-with-combined-components.md
│   │   │   │   ├── 15-lru-cache-design.md
│   │   │   │   ├── 16-lfu-cache-design.md
│   │   │   │   ├── 17-time-based-key-value-store-and-design-problems.md
│   │   │   │   └── 18-randomized-set-o1-insert-delete-and-sample.md
│   │   │   ├── SC05-Streaming-Trackers-and-Resource-Control-Design/
│   │   │   │   ├── 19-design-streaming-median-and-frequency-trackers.md
│   │   │   │   └── 20-design-rate-limiter-and-cache-followups.md
│   │   │   ├── PROMPT-Heaps-Priority-Queues-and-Data-Structure-Design.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-top-k-streaming-tracker.md
│   │   │   │   ├── 02-running-median-service.md
│   │   │   │   ├── 03-implement-an-lru-cache.md
│   │   │   │   ├── 04-implement-an-lfu-cache.md
│   │   │   │   ├── 05-composite-data-structure-interview-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 25-Range-Query-Data-Structures/
│   │       ├── SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/
│   │       │   ├── 01-range-query-problem-fundamentals.md
│   │       │   ├── 02-prefix-sums-for-range-queries.md
│   │       │   └── 03-difference-arrays-and-range-updates.md
│   │       ├── SC02-Fenwick-Trees-and-Dynamic-Prefix-Queries/
│   │       │   ├── 04-fenwick-tree-binary-indexed-tree.md
│   │       │   └── 05-fenwick-tree-point-updates-and-prefix-queries.md
│   │       ├── SC03-Segment-Trees-Updates-and-Lazy-Propagation/
│   │       │   ├── 06-segment-tree-fundamentals.md
│   │       │   ├── 07-segment-tree-range-queries-and-point-updates.md
│   │       │   ├── 08-lazy-propagation-for-range-updates.md
│   │       │   └── 09-iterative-segment-trees.md
│   │       ├── SC04-Static-Range-Queries-and-Structure-Selection/
│   │       │   ├── 10-sparse-table-for-static-range-queries.md
│   │       │   ├── 11-choosing-between-prefix-sums-fenwick-and-segment-trees.md
│   │       │   ├── 12-range-query-complexity-and-correctness.md
│   │       │   └── 17-range-minimum-query-and-idempotent-operations.md
│   │       ├── SC05-Advanced-Offline-Dynamic-and-Persistent-Structures/
│   │       │   ├── 13-sqrt-decomposition-and-mos-algorithm.md
│   │       │   ├── 14-interval-trees-and-merge-sort-trees.md
│   │       │   ├── 15-order-statistics-trees-and-dynamic-rank.md
│   │       │   └── 16-persistent-segment-tree-awareness.md
│   │       ├── PROMPT-Range-Query-Data-Structures.md
│   │       ├── Projects/
│   │       │   ├── 01-range-query-engine.md
│   │       │   ├── 02-dynamic-range-statistics-tool.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C04-Graph Algorithms and Network Optimization/
│   │   ├── 18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/
│   │   │   ├── SC01-Graph-Representation-and-Cost-Models/
│   │   │   │   ├── 01-graph-representations.md
│   │   │   │   ├── 02-directed-vs-undirected-and-weighted-vs-unweighted-graphs.md
│   │   │   │   └── 03-adjacency-list-matrix-edge-list-and-space-costs.md
│   │   │   ├── SC02-BFS-DFS-Connectivity-and-Grid-Traversal/
│   │   │   │   ├── 04-breadth-first-search.md
│   │   │   │   ├── 05-depth-first-search.md
│   │   │   │   ├── 06-connected-components-and-cycle-detection.md
│   │   │   │   ├── 07-grid-and-matrix-graph-problems.md
│   │   │   │   └── 08-flood-fill-and-connected-regions.md
│   │   │   ├── SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/
│   │   │   │   ├── 09-multi-source-bfs-and-distance-transform.md
│   │   │   │   ├── 10-shortest-path-in-unweighted-graphs.md
│   │   │   │   ├── 11-bfs-state-space-and-visited-state-design.md
│   │   │   │   └── 12-bipartite-graphs-and-two-coloring.md
│   │   │   ├── SC04-DAGs-and-Topological-Ordering/
│   │   │   │   ├── 13-topological-sort.md
│   │   │   │   └── 14-kahn-algorithm-and-dfs-topological-sort.md
│   │   │   ├── SC05-Union-Find-and-Dynamic-Connectivity/
│   │   │   │   ├── 15-union-find.md
│   │   │   │   ├── 16-union-by-rank-size-and-path-compression.md
│   │   │   │   └── 17-disjoint-set-connectivity-and-cycle-detection.md
│   │   │   ├── SC06-Dijkstra-and-Implicit-Graph-Applications/
│   │   │   │   ├── 18-dijkstra-shortest-paths.md
│   │   │   │   ├── 19-dijkstra-stale-entries-path-reconstruction-and-negative-edge-counterexample.md
│   │   │   │   └── 20-graph-cloning-and-implicit-graphs.md
│   │   │   ├── PROMPT-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-dependency-resolver.md
│   │   │   │   ├── 02-multi-source-bfs-and-connectivity-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 24-Advanced-Graph-Algorithms-and-Tree-Structures/
│   │       ├── SC01-Graph-Selection-and-Advanced-Shortest-Paths/
│   │       │   ├── 01-graph-algorithm-selection-guide.md
│   │       │   ├── 02-bellman-ford-shortest-paths.md
│   │       │   ├── 03-floyd-warshall-all-pairs-shortest-paths.md
│   │       │   ├── 08-shortest-paths-with-special-constraints.md
│   │       │   ├── 10-a-star-search-and-heuristics.md
│   │       │   ├── 11-bidirectional-search-and-0-1-bfs.md
│   │       │   └── 17-graph-algorithm-complexity-and-tradeoffs.md
│   │       ├── SC02-Spanning-Trees-Connectivity-and-Dependency-Analysis/
│   │       │   ├── 04-minimum-spanning-trees-kruskal-and-prim.md
│   │       │   ├── 05-strongly-connected-components.md
│   │       │   ├── 06-bridges-and-articulation-points.md
│   │       │   ├── 07-advanced-union-find-patterns.md
│   │       │   ├── 09-advanced-topological-ordering-and-dependency-analysis.md
│   │       │   └── 23-strongly-connected-components-tarjan-vs-kosaraju.md
│   │       ├── SC03-Path-Feasibility-and-Computational-Hardness/
│   │       │   ├── 12-eulerian-and-hamiltonian-paths-introduction.md
│   │       │   └── 16-hamiltonian-path-and-np-completeness-awareness.md
│   │       ├── SC04-Network-Flow-Matching-and-Assignment/
│   │       │   ├── 13-network-flow-and-max-flow-min-cut-introduction.md
│   │       │   ├── 14-bipartite-matching-introduction.md
│   │       │   ├── 15-hungarian-assignment-algorithm-intuition.md
│   │       │   └── 24-max-flow-edmonds-karp-and-dinic-awareness.md
│   │       ├── SC05-Balanced-Trees-Traversal-and-Ancestor-Queries/
│   │       │   ├── 18-avl-trees-and-rotations.md
│   │       │   ├── 19-red-black-trees-and-balancing-invariants.md
│   │       │   ├── 20-morris-traversal-and-constant-space-traversal.md
│   │       │   ├── 21-euler-tour-and-subtree-queries.md
│   │       │   └── 22-binary-lifting-and-fast-lca.md
│   │       ├── SC06-Iterative-Graph-Ranking/
│   │       │   └── 25-pagerank-and-iterative-graph-ranking.md
│   │       ├── PROMPT-Advanced-Graph-Algorithms-and-Tree-Structures.md
│   │       ├── Projects/
│   │       │   ├── 01-graph-routing-and-algorithm-comparison.md
│   │       │   ├── 02-dependency-analysis-and-critical-path-tool.md
│   │       │   ├── 03-advanced-graph-correctness-and-selection-lab.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C05-Algorithm Design Paradigms and Optimization/
│   │   ├── 09-Recursion-and-Divide-and-Conquer/
│   │   │   ├── SC01-Recursion-Call-Stack-and-Complexity/
│   │   │   │   ├── 01-recursion-and-the-call-stack.md
│   │   │   │   ├── 02-recursion-trees-and-recursive-complexity.md
│   │   │   │   ├── 03-base-cases-progress-and-recursive-return-values.md
│   │   │   │   └── 04-recursion-tree-vs-call-stack-and-auxiliary-space.md
│   │   │   ├── SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/
│   │   │   │   ├── 05-divide-and-conquer.md
│   │   │   │   ├── 06-recurrence-relations-and-master-theorem-intuition.md
│   │   │   │   └── 09-divide-and-conquer-combine-invariants.md
│   │   │   ├── SC03-Recursive-Applications-and-Explicit-Stack-Simulation/
│   │   │   │   ├── 07-recursive-array-and-string-problems.md
│   │   │   │   └── 08-iterative-simulation-with-explicit-stack.md
│   │   │   ├── PROMPT-Recursion-and-Divide-and-Conquer.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-recursive-to-iterative-equivalence-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 19-Backtracking-and-Combinatorial-Search/
│   │   │   ├── SC01-Backtracking-Templates-and-Combinatorial-Enumeration/
│   │   │   │   ├── 01-backtracking.md
│   │   │   │   ├── 02-permutations-combinations-and-subsets.md
│   │   │   │   ├── 03-include-exclude-and-choice-loop-templates.md
│   │   │   │   ├── 04-combination-sum-and-reuse-vs-no-reuse.md
│   │   │   │   └── 05-duplicate-aware-subsets-and-permutations.md
│   │   │   ├── SC02-Constraints-Pruning-and-Search-Correctness/
│   │   │   │   ├── 06-constraint-satisfaction-and-pruning.md
│   │   │   │   ├── 07-combinatorial-counting-and-search-space-pruning.md
│   │   │   │   └── 12-pruning-correctness-and-undoing-state.md
│   │   │   ├── SC03-Grid-Puzzle-and-Partitioning-Applications/
│   │   │   │   ├── 08-word-search-and-grid-backtracking.md
│   │   │   │   ├── 09-n-queens-and-constraint-propagation.md
│   │   │   │   ├── 10-sudoku-and-search-ordering.md
│   │   │   │   └── 11-palindrome-partitioning-and-solution-enumeration.md
│   │   │   ├── PROMPT-Backtracking-and-Combinatorial-Search.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-backtracking-puzzle-solver.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 20-Greedy-Algorithms-and-Optimization/
│   │   │   ├── SC01-Greedy-Fundamentals-Proof-and-Counterexamples/
│   │   │   │   ├── 01-greedy-algorithm-fundamentals.md
│   │   │   │   ├── 02-greedy-choice-property-and-correctness.md
│   │   │   │   ├── 07-proving-or-disproving-a-greedy-strategy.md
│   │   │   │   ├── 08-greedy-vs-dynamic-programming.md
│   │   │   │   ├── 09-exchange-arguments-stays-ahead-and-cut-property.md
│   │   │   │   └── 12-greedy-failure-counterexamples-and-dp-alternatives.md
│   │   │   ├── SC02-Interval-Reachability-and-Circular-Optimization/
│   │   │   │   ├── 03-interval-scheduling-and-activity-selection.md
│   │   │   │   ├── 04-jump-game-and-reachability-patterns.md
│   │   │   │   └── 05-gas-station-and-circular-optimization-problems.md
│   │   │   ├── SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/
│   │   │   │   ├── 06-huffman-coding-and-greedy-construction.md
│   │   │   │   ├── 10-sorting-based-greedy-and-resource-assignment.md
│   │   │   │   └── 11-heap-assisted-greedy-and-task-scheduling.md
│   │   │   ├── PROMPT-Greedy-Algorithms-and-Optimization.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-interval-scheduling-optimizer.md
│   │   │   │   ├── 02-resource-allocation-planner.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 21-Dynamic-Programming-Foundations-and-Core-Patterns/
│   │   │   ├── SC01-DP-State-Transitions-and-Execution-Strategies/
│   │   │   │   ├── 01-what-dynamic-programming-is.md
│   │   │   │   ├── 02-state-transition-and-base-case-design.md
│   │   │   │   ├── 03-memoization-vs-tabulation.md
│   │   │   │   └── 22-impossible-states-infinity-and-overflow-awareness.md
│   │   │   ├── SC02-One-and-Two-Dimensional-DP-Foundations/
│   │   │   │   ├── 04-one-dimensional-dp-patterns.md
│   │   │   │   ├── 05-climbing-stairs-house-robber-and-min-cost-path.md
│   │   │   │   └── 06-two-dimensional-dp-patterns.md
│   │   │   ├── SC03-Knapsack-Subset-Sum-and-Counting/
│   │   │   │   ├── 07-knapsack-and-subset-sum.md
│   │   │   │   ├── 08-zero-one-knapsack-update-order-and-subset-sum.md
│   │   │   │   ├── 09-unbounded-knapsack-and-coin-change.md
│   │   │   │   ├── 10-counting-vs-minimization-and-order-of-combinations.md
│   │   │   │   └── 11-partition-equal-subset-and-target-sum.md
│   │   │   ├── SC04-Grid-and-Sequence-Dynamic-Programming/
│   │   │   │   ├── 12-grid-path-and-matrix-dp.md
│   │   │   │   ├── 13-edit-distance-and-sequence-alignment.md
│   │   │   │   ├── 14-longest-common-subsequence-and-longest-common-substring.md
│   │   │   │   ├── 15-longest-increasing-subsequence.md
│   │   │   │   └── 16-lis-quadratic-dp-and-binary-search-optimization.md
│   │   │   ├── SC05-Reconstruction-and-Space-Optimization/
│   │   │   │   ├── 17-reconstructing-optimal-solutions-and-parent-pointers.md
│   │   │   │   └── 18-space-optimization-in-dynamic-programming.md
│   │   │   ├── SC06-State-Machine-Palindrome-and-Segmentation-DP/
│   │   │   │   ├── 19-state-machine-dp-stock-trading-and-maximum-profit.md
│   │   │   │   ├── 20-palindrome-dp-and-minimum-cuts.md
│   │   │   │   └── 21-word-break-and-segmentation-dp.md
│   │   │   ├── PROMPT-Dynamic-Programming-Foundations-and-Core-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-fuzzy-text-matcher.md
│   │   │   │   ├── 02-dynamic-programming-pattern-library.md
│   │   │   │   ├── 03-dp-recurrence-derivation-and-brute-force-validation.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 23-Advanced-Dynamic-Programming-and-State-Space-Optimization/
│   │   │   ├── SC01-Interval-Partition-Tree-and-DAG-DP/
│   │   │   │   ├── 01-interval-and-partition-dp.md
│   │   │   │   ├── 02-tree-dynamic-programming.md
│   │   │   │   ├── 03-rerooting-dp-and-all-node-answers.md
│   │   │   │   └── 07-dag-dynamic-programming.md
│   │   │   ├── SC02-Bitmask-Digit-Game-and-Resource-State-DP/
│   │   │   │   ├── 04-bitmask-dynamic-programming-introduction.md
│   │   │   │   ├── 05-bitmask-dynamic-programming.md
│   │   │   │   ├── 06-digit-dp-tight-leading-zero-and-state-design.md
│   │   │   │   ├── 08-game-theory-state-minimax-and-memoization.md
│   │   │   │   └── 09-multidimensional-resource-constrained-dp.md
│   │   │   ├── SC03-Advanced-Transition-and-Complexity-Optimization/
│   │   │   │   ├── 10-dp-with-monotonic-queue-and-binary-search.md
│   │   │   │   ├── 11-divide-and-conquer-dp-optimization-awareness.md
│   │   │   │   └── 12-convex-hull-trick-awareness-and-preconditions.md
│   │   │   ├── PROMPT-Advanced-Dynamic-Programming-and-State-Space-Optimization.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-advanced-dp-state-design-and-oracle-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/
│   │       ├── SC01-Advanced-Search-Randomization-and-Game-Strategies/
│   │       │   ├── 01-meet-in-the-middle.md
│   │       │   ├── 02-randomized-algorithms-and-hashing-tradeoffs.md
│   │       │   ├── 03-game-theory-minimax-and-game-dp.md
│   │       │   └── 04-reservoir-sampling-and-fisher-yates-shuffle.md
│   │       ├── SC02-Algorithm-Selection-Reduction-and-Complexity-Bounds/
│   │       │   ├── 05-choosing-between-greedy-dp-and-backtracking.md
│   │       │   ├── 06-reducing-one-problem-to-a-known-pattern.md
│   │       │   ├── 07-approximating-and-bounding-complexity.md
│   │       │   └── 08-problem-reduction-and-transforming-objectives.md
│   │       ├── SC03-Offline-Queries-and-Sequence-Pattern-Combinations/
│   │       │   ├── 09-offline-query-processing-and-sort-by-events.md
│   │       │   ├── 10-heap-plus-hash-map-and-lazy-deletion.md
│   │       │   ├── 11-sliding-window-plus-monotonic-deque.md
│   │       │   ├── 12-prefix-sum-plus-hashing-and-binary-search.md
│   │       │   ├── 13-binary-search-plus-greedy-feasibility.md
│   │       │   └── 14-sorting-plus-two-pointers-and-interval-sweep.md
│   │       ├── SC04-Graph-Trie-and-DP-Hybrid-Algorithms/
│   │       │   ├── 15-graph-plus-bitmask-state-search.md
│   │       │   ├── 16-trie-plus-dfs-backtracking.md
│   │       │   └── 17-dynamic-programming-plus-binary-search-and-graph-topology.md
│   │       ├── SC05-Branch-and-Bound-Hardness-and-Approximation/
│   │       │   ├── 18-branch-and-bound-vs-backtracking.md
│   │       │   ├── 19-computationally-hard-problem-families-and-exact-solution-limitations.md
│   │       │   ├── 20-p-np-np-hard-np-complete-and-polynomial-time-reductions.md
│   │       │   └── 21-approximation-algorithms-guarantees-and-heuristic-tradeoffs.md
│   │       ├── PROMPT-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms.md
│   │       ├── Projects/
│   │       │   ├── 01-mixed-pattern-challenge-set.md
│   │       │   ├── 02-hybrid-pattern-transfer-challenge.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C06-Specialized Mathematical, Bitwise and String Algorithms/
│   │   ├── 22-Bit-Manipulation-and-Bitwise-Algorithms/
│   │   │   ├── SC01-Binary-Representation-Masks-and-Integer-Semantics/
│   │   │   │   ├── 01-binary-representation-and-bitwise-operators.md
│   │   │   │   ├── 02-bit-masks-and-bit-flags.md
│   │   │   │   ├── 03-setting-clearing-toggling-and-checking-bits.md
│   │   │   │   ├── 04-shifts-and-integer-bit-properties.md
│   │   │   │   └── 11-python-unbounded-integers-and-fixed-width-masks.md
│   │   │   ├── SC02-Bit-Counting-XOR-and-Correctness/
│   │   │   │   ├── 05-counting-set-bits-and-hamming-weight.md
│   │   │   │   ├── 06-xor-patterns-and-single-number-problems.md
│   │   │   │   ├── 09-bit-tricks-and-common-interview-patterns.md
│   │   │   │   └── 10-bit-manipulation-correctness-and-edge-cases.md
│   │   │   ├── SC03-Bitset-Subset-and-Submask-Enumeration/
│   │   │   │   ├── 07-subsets-using-bitmasks.md
│   │   │   │   ├── 08-bitsets-bitmaps-and-set-operations.md
│   │   │   │   └── 12-submask-enumeration-and-bitwise-trie-preview.md
│   │   │   ├── PROMPT-Bit-Manipulation-and-Bitwise-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-bitwise-utility-library.md
│   │   │   │   ├── 02-subset-enumeration-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 26-String-Algorithms-and-Text-Search/
│   │   │   ├── SC01-Exact-Matching-Prefix-Functions-and-Periodicity/
│   │   │   │   ├── 01-string-matching-fundamentals.md
│   │   │   │   ├── 02-kmp-and-prefix-function.md
│   │   │   │   ├── 03-z-algorithm.md
│   │   │   │   └── 12-string-periodicity-borders-and-repeated-patterns.md
│   │   │   ├── SC02-Rolling-Hashes-and-Collision-Verification/
│   │   │   │   ├── 04-rolling-hash-and-rabin-karp.md
│   │   │   │   ├── 05-rabin-karp-and-multi-pattern-hashing.md
│   │   │   │   └── 11-rolling-hash-collision-verification-and-double-hashing.md
│   │   │   ├── SC03-Palindrome-and-String-DP-Relationships/
│   │   │   │   ├── 06-manacher-and-palindromic-substrings.md
│   │   │   │   └── 09-longest-common-prefix-and-string-dp-links.md
│   │   │   ├── SC04-Multi-Pattern-Automata-and-Tokenization/
│   │   │   │   ├── 07-aho-corasick-multi-pattern-search.md
│   │   │   │   ├── 10-text-processing-for-logs-and-tokenization.md
│   │   │   │   └── 14-automata-based-matching-and-tokenization-boundaries.md
│   │   │   ├── SC05-Suffix-Structures-and-LCP/
│   │   │   │   ├── 08-suffix-arrays-and-suffix-trees-introduction.md
│   │   │   │   └── 13-suffix-array-lcp-construction-awareness.md
│   │   │   ├── PROMPT-String-Algorithms-and-Text-Search.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-substring-search-engine-benchmark.md
│   │   │   │   ├── 02-log-pattern-scanner-with-aho-corasick.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 27-Math-Number-Theory-Combinatorics-and-Geometry/
│   │       ├── SC01-Number-Theory-Primes-and-Integer-Arithmetic/
│   │       │   ├── 01-gcd-lcm-and-euclidean-algorithm.md
│   │       │   ├── 02-primes-and-sieve-of-eratosthenes.md
│   │       │   ├── 03-modular-arithmetic-and-fast-exponentiation.md
│   │       │   ├── 06-modular-inverses-and-primality-assumptions.md
│   │       │   ├── 07-prime-factorization-and-divisor-enumeration.md
│   │       │   └── 08-integer-square-root-and-overflow-aware-arithmetic.md
│   │       ├── SC02-Combinatorics-Probability-and-Counting/
│   │       │   ├── 04-combinatorics-nCr-and-counting-with-modulo.md
│   │       │   ├── 05-probability-and-expected-value-for-interviews.md
│   │       │   └── 09-inclusion-exclusion-and-counting-complements.md
│   │       ├── SC03-Computational-Geometry-and-Sweep-Algorithms/
│   │       │   ├── 10-basic-computational-geometry-and-line-sweep.md
│   │       │   ├── 11-convex-hull-and-closest-pair-introduction.md
│   │       │   └── 12-orientation-cross-product-and-segment-intersection.md
│   │       ├── PROMPT-Math-Number-Theory-Combinatorics-and-Geometry.md
│   │       ├── Projects/
│   │       │   ├── 01-number-theory-toolkit.md
│   │       │   ├── 02-geometry-problem-set.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C07-Applied DSA for Data, Systems and AI Engineering/
│   │   ├── 29-Probabilistic-Streaming-and-Advanced-Data-Structures/
│   │   │   ├── SC01-Approximate-Membership-and-Filter-Tradeoffs/
│   │   │   │   ├── 01-why-approximate-data-structures-exist.md
│   │   │   │   ├── 02-bloom-filter-and-counting-bloom-filter.md
│   │   │   │   └── 03-cuckoo-filters-and-deletion-tradeoffs.md
│   │   │   ├── SC02-Frequency-Cardinality-and-Quantile-Sketches/
│   │   │   │   ├── 04-count-min-sketch-and-frequency-estimation.md
│   │   │   │   ├── 05-hyperloglog-and-cardinality-estimation.md
│   │   │   │   ├── 06-quantile-sketches-tdigest-and-kll-intuition.md
│   │   │   │   ├── 10-heavy-hitters-and-streaming-algorithms.md
│   │   │   │   └── 15-error-bounds-mergeability-and-memory-budgeting.md
│   │   │   ├── SC03-Ordered-Hash-Based-and-Bitmap-Structures/
│   │   │   │   ├── 07-skip-lists.md
│   │   │   │   ├── 08-cuckoo-and-open-addressing-hash-tables.md
│   │   │   │   ├── 09-consistent-hashing-and-hash-rings.md
│   │   │   │   └── 13-bitmap-and-compressed-bitmap-use-cases.md
│   │   │   ├── SC04-Streaming-Windows-Sampling-and-Expiration/
│   │   │   │   ├── 11-sliding-window-statistics-over-streams.md
│   │   │   │   ├── 12-reservoir-sampling-for-unbounded-streams.md
│   │   │   │   └── 14-sliding-window-expiration-and-event-time-intuition.md
│   │   │   ├── PROMPT-Probabilistic-Streaming-and-Advanced-Data-Structures.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-bloom-filter-deduplicator.md
│   │   │   │   ├── 02-streaming-analytics-sketch-library.md
│   │   │   │   ├── 03-consistent-hash-ring-simulator.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/
│   │   │   ├── SC01-Memory-Hierarchy-and-External-Memory-Algorithms/
│   │   │   │   ├── 01-memory-hierarchy-and-io-cost-model.md
│   │   │   │   ├── 04-external-merge-sort.md
│   │   │   │   └── 12-external-memory-algorithms-and-io-aware-complexity.md
│   │   │   ├── SC02-Storage-Indexes-Integrity-and-Write-Tradeoffs/
│   │   │   │   ├── 02-b-trees-and-b-plus-trees.md
│   │   │   │   ├── 03-lsm-trees-memtables-and-compaction.md
│   │   │   │   ├── 09-inverted-indexes-postings-lists-and-intersection.md
│   │   │   │   ├── 10-merkle-trees-and-integrity-comparison.md
│   │   │   │   └── 13-compression-vs-query-speed-and-write-amplification.md
│   │   │   ├── SC03-Join-Partitioning-and-Distributed-Aggregation/
│   │   │   │   ├── 05-hash-joins-sort-merge-joins-and-nested-loops.md
│   │   │   │   ├── 06-partitioning-sharding-and-skew-handling.md
│   │   │   │   ├── 08-mapreduce-style-algorithm-design.md
│   │   │   │   └── 11-partitioned-hash-aggregation-and-spill-handling.md
│   │   │   ├── SC04-Columnar-Encoding-and-Compression/
│   │   │   │   └── 07-columnar-encoding-run-length-and-dictionary.md
│   │   │   ├── PROMPT-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-mini-lsm-key-value-store.md
│   │   │   │   ├── 02-external-sort-for-large-files.md
│   │   │   │   ├── 03-join-algorithm-comparison.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 31-Similarity-Search-Retrieval-and-AI-Algorithms/
│   │   │   ├── SC01-Similarity-Metrics-and-Exact-Spatial-Search/
│   │   │   │   ├── 01-nearest-neighbor-search-fundamentals.md
│   │   │   │   ├── 02-distance-metrics-cosine-dot-product-and-l2.md
│   │   │   │   └── 03-kd-trees-and-ball-trees.md
│   │   │   ├── SC02-Hash-Based-Similarity-and-Approximate-Vector-Indexes/
│   │   │   │   ├── 04-minhash-and-jaccard-similarity.md
│   │   │   │   ├── 05-locality-sensitive-hashing.md
│   │   │   │   ├── 06-hnsw-and-graph-based-ann-search.md
│   │   │   │   ├── 07-inverted-file-index-ivf-and-clustering-for-ann.md
│   │   │   │   └── 08-product-quantization-pq-and-compressed-vector-search.md
│   │   │   ├── SC03-Sparse-Retrieval-Ranking-and-Graph-Search/
│   │   │   │   ├── 09-top-k-retrieval-and-reranking-with-heaps.md
│   │   │   │   ├── 10-sparse-matrix-operations-coo-csr-csc-and-nonzero-complexity.md
│   │   │   │   ├── 11-bm25-and-postings-merge-algorithm-intuition.md
│   │   │   │   ├── 12-hybrid-retrieval-and-reciprocal-rank-fusion.md
│   │   │   │   └── 13-graph-traversal-and-pagerank-for-knowledge-retrieval.md
│   │   │   ├── SC04-Decoding-Tokenization-and-Sampling-Algorithms/
│   │   │   │   ├── 14-beam-search-and-constrained-decoding.md
│   │   │   │   ├── 15-tokenizer-merge-algorithms-and-priority-queue-intuition.md
│   │   │   │   └── 16-top-k-top-p-and-seeded-sampling.md
│   │   │   ├── SC05-Retrieval-Benchmarking-and-Tradeoffs/
│   │   │   │   └── 17-recall-latency-memory-benchmark-methodology.md
│   │   │   ├── PROMPT-Similarity-Search-Retrieval-and-AI-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-mini-vector-search-engine.md
│   │   │   │   ├── 02-retrieval-quality-vs-cost-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/
│   │       ├── SC01-Workflow-DAGs-Planning-and-Incremental-Computation/
│   │       │   ├── 01-dag-scheduling-and-task-planning-search.md
│   │       │   ├── 03-agent-workflow-graphs-and-state-machines.md
│   │       │   ├── 05-monte-carlo-tree-search-intuition-and-exploration-exploitation.md
│   │       │   └── 10-graph-dependency-incremental-recomputation.md
│   │       ├── SC02-Rate-Limiting-Scheduling-and-Resource-Allocation/
│   │       │   ├── 02-rate-limiting-token-bucket-and-leaky-bucket.md
│   │       │   ├── 06-priority-fairness-deadlines-and-starvation.md
│   │       │   ├── 07-bin-packing-and-resource-allocation-heuristics.md
│   │       │   └── 08-batching-and-queue-scheduling-for-inference.md
│   │       ├── SC03-Caching-Eviction-and-Memory-Budgets/
│   │       │   ├── 04-caching-and-memoization-for-llm-applications.md
│   │       │   └── 09-cache-eviction-and-reuse-under-memory-budgets.md
│   │       ├── SC04-Streaming-Metering-and-Cost-Aggregation/
│   │       │   └── 11-streaming-usage-metering-and-cost-aggregation.md
│   │       ├── PROMPT-Applied-AI-Agent-Scheduling-and-Resource-Algorithms.md
│   │       ├── Projects/
│   │       │   ├── 01-agent-task-dag-scheduler.md
│   │       │   ├── 02-rate-limiter-and-llm-request-queue.md
│   │       │   ├── 03-bounded-agent-scheduler-and-fairness-test.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C08-Interview Preparation, Practice and Integrated Capstones/
│   │   ├── 33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/
│   │   │   ├── SC01-Pattern-Recognition-Constraints-and-Invalid-Signals/
│   │   │   │   ├── 01-pattern-recognition-and-problem-classification.md
│   │   │   │   ├── 02-pattern-recognition-drills.md
│   │   │   │   ├── 03-reading-constraints-and-estimating-feasible-complexity.md
│   │   │   │   └── 04-problem-signals-vs-proof-and-false-pattern-matches.md
│   │   │   ├── SC02-Sequence-Search-and-Data-Structure-Pattern-Selection/
│   │   │   │   ├── 05-arrays-strings-and-hashing-pattern-selection.md
│   │   │   │   ├── 06-contiguous-window-vs-prefix-sum-vs-kadane.md
│   │   │   │   ├── 07-pattern-selection-for-sorted-and-monotone-search.md
│   │   │   │   └── 08-linked-list-stack-queue-and-heap-pattern-selection.md
│   │   │   ├── SC03-Graph-State-Space-and-Paradigm-Selection/
│   │   │   │   ├── 09-tree-graph-and-state-space-pattern-selection.md
│   │   │   │   └── 10-greedy-vs-backtracking-vs-dp-decision-framework.md
│   │   │   ├── SC04-Optimization-Preprocessing-and-Correctness-Defense/
│   │   │   │   ├── 11-brute-force-to-optimized-solution-derivation.md
│   │   │   │   ├── 12-repeated-computation-and-preprocessing-tradeoffs.md
│   │   │   │   └── 13-correctness-and-invariant-defense-drills.md
│   │   │   ├── SC05-Hybrid-Pattern-Transfer-and-Changed-Constraints/
│   │   │   │   ├── 14-combined-pattern-selection-and-transfer.md
│   │   │   │   └── 15-followup-constraints-that-invalidate-the-original-solution.md
│   │   │   ├── PROMPT-Interview-Pattern-Recognition-and-Constraint-Driven-Selection.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-pattern-recognition-practice-engine.md
│   │   │   │   ├── 02-untagged-pattern-classification-and-counterexample-drill.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 34-Online-Assessments-and-Implementation-Debugging/
│   │   │   ├── SC01-Assessment-Formats-IO-and-Question-Triage/
│   │   │   │   ├── 01-online-assessment-formats-and-platform-specific-rules.md
│   │   │   │   ├── 02-stdin-stdout-parsing-and-multiple-test-cases.md
│   │   │   │   ├── 03-function-only-vs-standalone-program-submissions.md
│   │   │   │   └── 04-time-budget-and-question-triage.md
│   │   │   ├── SC02-Boundary-Inputs-and-Implementation-Debugging/
│   │   │   │   ├── 05-hidden-test-case-strategy-and-boundary-inputs.md
│   │   │   │   ├── 06-common-python-index-mutation-and-aliasing-bugs.md
│   │   │   │   ├── 07-recursion-depth-and-memory-limit-debugging.md
│   │   │   │   ├── 08-off-by-one-and-infinite-loop-debugging.md
│   │   │   │   └── 09-graph-visited-state-and-dp-initialization-bugs.md
│   │   │   ├── SC03-Differential-Adversarial-and-Resource-Limit-Testing/
│   │   │   │   ├── 10-differential-testing-with-small-brute-force-oracles.md
│   │   │   │   ├── 11-randomized-and-adversarial-test-generation.md
│   │   │   │   └── 12-debugging-time-limit-and-memory-limit-exceeded.md
│   │   │   ├── SC04-Timed-Practice-and-Assessment-Integrity/
│   │   │   │   ├── 13-timed-coding-practice-strategy.md
│   │   │   │   └── 14-honest-assessment-rules-and-no-unauthorized-assistance.md
│   │   │   ├── PROMPT-Online-Assessments-and-Implementation-Debugging.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-timed-online-assessment-with-hidden-tests.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 35-Live-Coding-Interviews-and-Follow-Up-Variations/
│   │   │   ├── SC01-Mock-Interview-Communication-and-Problem-Framing/
│   │   │   │   ├── 01-mock-interview-routine.md
│   │   │   │   ├── 02-think-aloud-without-narrating-every-keystroke.md
│   │   │   │   ├── 03-clarifying-ambiguous-requirements-and-constraints.md
│   │   │   │   └── 04-explaining-brute-force-and-alternative-approaches.md
│   │   │   ├── SC02-Time-Management-Independent-Coding-and-Dry-Runs/
│   │   │   │   ├── 05-interview-time-boxing-and-hint-recovery.md
│   │   │   │   ├── 06-coding-without-autocomplete-or-execution-when-required.md
│   │   │   │   └── 07-dry-runs-and-counterexamples-under-pressure.md
│   │   │   ├── SC03-Follow-Up-Constraints-Generalization-and-Reporting/
│   │   │   │   ├── 08-followups-changing-input-size-or-memory-budget.md
│   │   │   │   ├── 09-followups-streaming-online-and-dynamic-updates.md
│   │   │   │   ├── 10-followups-duplicates-negative-values-and-ordering.md
│   │   │   │   ├── 11-followups-reconstructing-solutions-and-reporting-all-answers.md
│   │   │   │   └── 12-followups-generalizing-one-pattern-to-another.md
│   │   │   ├── SC04-Uncertainty-and-Partial-Correctness/
│   │   │   │   └── 13-communicating-uncertainty-and-partial-correctness.md
│   │   │   ├── PROMPT-Live-Coding-Interviews-and-Follow-Up-Variations.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-live-mock-with-adversarial-followups.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 36-Company-and-Role-Specific-Interview-Preparation/
│   │   │   ├── SC01-Interview-Verification-and-Employer-Specific-Preparation/
│   │   │   │   ├── 01-interview-process-verification-and-recruiter-questions.md
│   │   │   │   ├── 02-big-tech-and-product-company-preparation.md
│   │   │   │   ├── 03-gcc-and-global-enterprise-technical-coding-preparation.md
│   │   │   │   ├── 04-private-bank-fintech-and-risk-engineering-preparation.md
│   │   │   │   ├── 05-big-four-consulting-and-it-services-preparation.md
│   │   │   │   ├── 06-startup-and-practical-engineering-coding-preparation.md
│   │   │   │   └── 12-source-dated-company-question-research-and-evidence-limits.md
│   │   │   ├── SC02-Engineering-Role-Specific-Preparation/
│   │   │   │   ├── 07-ai-ml-and-applied-ai-coding-preparation.md
│   │   │   │   └── 08-backend-data-platform-and-infrastructure-preparation.md
│   │   │   ├── SC03-Seniority-Assessment-Boundaries-and-AI-Permission/
│   │   │   │   ├── 09-role-seniority-and-difficulty-calibration.md
│   │   │   │   ├── 10-machine-coding-vs-dsa-vs-system-design-boundaries.md
│   │   │   │   └── 11-ai-assisted-assessments-and-employer-permission.md
│   │   │   ├── SC04-Individual-Gap-Analysis-and-Practice-Planning/
│   │   │   │   └── 13-individual-gap-analysis-and-targeted-practice-plan.md
│   │   │   ├── PROMPT-Company-and-Role-Specific-Interview-Preparation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-role-specific-interview-preparation-dossier.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/
│   │   │   ├── SC01-Spaced-Repetition-Error-Review-and-Scheduling/
│   │   │   │   ├── 01-spaced-repetition-practice-system.md
│   │   │   │   ├── 02-reviewing-failed-solutions-and-error-patterns.md
│   │   │   │   └── 09-review-scheduling-and-error-category-remediation.md
│   │   │   ├── SC02-Practice-Taxonomy-Scaffolding-and-Mixed-Sets/
│   │   │   │   ├── 03-question-bank-taxonomy-primary-and-secondary-pattern-tags.md
│   │   │   │   ├── 04-guided-to-independent-practice-and-fading-hints.md
│   │   │   │   ├── 05-interleaved-untagged-mixed-topic-practice.md
│   │   │   │   ├── 06-solving-mixed-topic-problems-under-time-limits.md
│   │   │   │   ├── 07-advanced-interview-question-bank.md
│   │   │   │   └── 08-difficulty-calibration-and-progressive-sets.md
│   │   │   ├── SC03-Independent-Transfer-Holdouts-and-Source-Integrity/
│   │   │   │   ├── 10-independent-re-solve-and-transfer-verification.md
│   │   │   │   ├── 11-unseen-holdout-and-contamination-control.md
│   │   │   │   └── 12-problem-source-licensing-and-original-question-design.md
│   │   │   ├── PROMPT-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems.md
│   │   │   ├── Practice_Bank/
│   │   │   │   ├── 01-Arrays-Strings-and-Hashing/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-025-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-045-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 02-Two-Pointers-Sliding-Windows-and-Prefix-Sums/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-015-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 03-Binary-Search/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-022-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 04-Sorting-Intervals-and-Greedy/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-012-problem-slots.md
│   │   │   │   │   ├── hard-007-problem-slots.md
│   │   │   │   │   ├── medium-026-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 05-Linked-Lists/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-010-problem-slots.md
│   │   │   │   │   ├── hard-003-problem-slots.md
│   │   │   │   │   ├── medium-017-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 06-Stacks-and-Queues/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-010-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-020-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 07-Trees-and-Tries/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-015-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 08-Heaps-and-Priority-Queues/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-007-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-018-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 09-Graphs-and-Union-Find/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-013-problem-slots.md
│   │   │   │   │   ├── hard-012-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 10-Recursion-and-Backtracking/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-022-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 11-Dynamic-Programming/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-012-problem-slots.md
│   │   │   │   │   ├── hard-015-problem-slots.md
│   │   │   │   │   ├── medium-043-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 12-Bit-Manipulation-and-Mathematics/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-003-problem-slots.md
│   │   │   │   │   ├── medium-014-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 13-Advanced-and-Mixed-Patterns/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-007-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-018-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── README.md
│   │   │   │   ├── holdout-selection-and-assessment-rules.md
│   │   │   │   └── problem-id-registry-and-source-manifest.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-practice-log-first-50-problems.md
│   │   │   │   ├── 02-advanced-problem-solving-portfolio.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 38-DSA-Capstones-and-Final-Interview-Readiness/
│   │       ├── SC01-Capstone-Scope-Toolkit-and-Complexity-Benchmarking/
│   │       │   ├── 01-capstone-requirements-and-success-criteria.md
│   │       │   ├── 02-building-a-reusable-dsa-algorithm-toolkit.md
│   │       │   ├── 03-benchmarking-and-complexity-validation.md
│   │       │   └── 10-baseline-vs-optimized-solution-evidence-and-complexity-audit.md
│   │       ├── SC02-Mock-Interviews-and-Role-Based-Readiness/
│   │       │   ├── 04-weekly-mock-interview-and-review-cycle.md
│   │       │   ├── 05-final-readiness-assessment.md
│   │       │   ├── 09-final-unseen-mixed-assessment-and-followup-defense.md
│   │       │   └── 11-interview-readiness-by-role-and-difficulty.md
│   │       ├── SC03-Project-Demonstration-and-System-Design-Bridge/
│   │       │   ├── 07-final-project-documentation-and-demonstration.md
│   │       │   └── 08-system-design-bridge-from-dsa-to-architecture.md
│   │       ├── SC04-Remediation-Revision-and-Retest/
│   │       │   ├── 06-gaps-remediation-and-revision-plan.md
│   │       │   └── 12-post-assessment-remediation-and-retest.md
│   │       ├── Assessment_Pack/
│   │       │   ├── README.md
│   │       │   ├── core-topic-gate-schedule.md
│   │       │   ├── diagnostic-baseline.md
│   │       │   ├── followup-variation-bank.md
│   │       │   ├── live-mock-interview-blueprints.md
│   │       │   ├── online-assessment-blueprints.md
│   │       │   ├── readiness-evidence-and-retest-log.md
│   │       │   ├── role-specific-mock-selection.md
│   │       │   └── untagged-mixed-assessment-blueprints.md
│   │       ├── PROMPT-DSA-Capstones-and-Final-Interview-Readiness.md
│   │       ├── Projects/
│   │       │   ├── 01-dsa-algorithm-toolkit-capstone.md
│   │       │   ├── 02-final-timed-interview-simulation.md
│   │       │   ├── 03-applied-dsa-capstone-and-role-specific-technical-defense.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── README.md
│   ├── core-advanced-and-specialist-boundaries.md
│   ├── curriculum-map.md
│   ├── interview-pattern-taxonomy.md
│   ├── learning-sequence-and-prerequisite-map.md
│   ├── practice-bank-and-progress-tracker.md
│   ├── role-wise-dsa-application-map.md
│   ├── source-register.md
│   └── stage-completion-standard.md
└── Python_Programming_&_DSA.md
```
