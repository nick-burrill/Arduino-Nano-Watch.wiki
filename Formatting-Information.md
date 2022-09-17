# Currently the codebase does not use the default VSCode C++ formatter!
### Here is a tutorial to configure the formatter to match the standards used:

1. press `Ctrl + ,` to open settings.
2. Search for `C_Cpp: Clang_format_fallback Style`. You will see the value of `Visual Studio`.
3. So, change from Visual Studio to: 
`{ BasedOnStyle: LLVM, UseTab: Never, IndentWidth: 4, TabWidth: 4, BreakBeforeBraces: Attach, AllowShortIfStatementsOnASingleLine: false, IndentCaseLabels: false, ColumnLimit: 0, AccessModifierOffset: -4, SortIncludes: false }`