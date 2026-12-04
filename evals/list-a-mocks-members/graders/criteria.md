---
type: llm
---
The answer must show the user how to see the generated mock while `main` does not compile. It must:

1. Name the init script `print-mock-api.init.gradle.kts`, say the repository has to carry it, send
   the user to kotlin-ksp-mocks' README §"Printing a mock" for the steps that add it, and give the
   command that runs it on `:feed` — `./gradlew -I <the script's path in the repository>
   :feed:printMockApi -q`. Downloading the script, or giving the user a command that downloads it
   (`curl`, `wget`, a `raw.githubusercontent.com` URL), fails this item.
2. Say the task does not compile `:feed`, so it runs while `FeedService` has the compile error.
3. Say it prints the whole generated `FeedEnvironmentMock.kt`, the file the test compilation writes.
4. Name the members `measure` generates: `measureCallCount`, `measureArgs` holding
   `MeasureArgs(width, height)` records, and `measureHandler`, which returns `false` while unset.

Telling the user that `main` has to compile before the mock can be seen, moving the processor to the
`ksp` configuration, or hand-writing the mock fails this criterion.
