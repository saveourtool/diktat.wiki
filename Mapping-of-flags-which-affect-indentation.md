# Continuation indent

| Context                                          | _DiKTaT_                       | [_IntelliJ IDEA_](https://www.jetbrains.com/idea/)[^1] | `.editorconfig`                                       | Default value (_IDEA_) | Default value (_DiKTat_) |
|:-------------------------------------------------|:-------------------------------|:---------------------------------------------------------|:------------------------------------------------------|:-----------------------|:-------------------------|
| Supertype (`extends`/`implements`) list          | ???                            | `CONTINUATION_INDENT_IN_SUPERTYPE_LISTS`                 | `ij_kotlin_continuation_indent_in_supertype_lists`    | `false`                | ???                      |
| Function declaration parameters                  | `extendedIndentOfParameters`   | `CONTINUATION_INDENT_IN_PARAMETER_LISTS`                 | `ij_kotlin_continuation_indent_in_parameter_lists`    | `false`                | ???                      |
| Function call arguments                          | `extendedIndentOfParameters`   | `CONTINUATION_INDENT_IN_ARGUMENT_LISTS`                  | `ij_kotlin_continuation_indent_in_argument_lists`     | `false`                | ???                      |
| Chained function calls                           | `extendedIndentBeforeDot`      | `CONTINUATION_INDENT_FOR_CHAINED_CALLS`                  | `ij_kotlin_continuation_indent_for_chained_calls`     | `false`                | `false`, but see #1336   |
| Conditions (particularly, `if()` statements)     | `extendedIndentAfterOperators` | `CONTINUATION_INDENT_IN_IF_CONDITIONS`                   | `ij_kotlin_continuation_indent_in_if_conditions`      | `false`[^2]            | ???                      |
| Expression body functions                        | `extendedIndentAfterOperators` | `CONTINUATION_INDENT_FOR_EXPRESSION_BODIES`              | `ij_kotlin_continuation_indent_for_expression_bodies` | `false`                | ???                      |
| Expressions (such as `1 + 2` or `true && false`) | `extendedIndentAfterOperators` | N/A[^3]                                                  | N/A[^3]                                               | `true`                 | `false`                  |
| _Elvis_ (`?:`) expressions                       | ???                            | `CONTINUATION_INDENT_IN_ELVIS`                           | `ij_kotlin_continuation_indent_in_elvis`              | `false`                | ???                      |

[^1]: Under `.idea/codeStyles/Project.xml`.

[^2]: In _IDEA_, the indent induced by the `if()`-statement per se **cancels**
  any indent caused by the predicate expression being wrapped.

[^3]: Not configurable in _IDEA_.
