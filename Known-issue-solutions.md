If you get to ScanLeft with p not initialized, this means that "goto skip" is being run unintentionally when task == tEval. This can happen when you create new Fail function, but forget to put "return 0" at its end.

To create new release:
- Check that last commit successfully passes tests in CI
- Create new release at github.com
- Sync in Visual Studio
- Rebuild x64
- Rebuild x86
- Collect files for release, ZIP
- Upload new release to github.com