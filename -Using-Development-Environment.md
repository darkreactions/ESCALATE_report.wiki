[Please see README file about the development folder hierarchy](https://docs.google.com/document/d/1DpFLx3LSE0PzS7E5SxPFKVUgPGIbsYI0NnEI3zJMA6k/edit)

When developing new Capture or Report capabilities, be sure to test in the development environment first before deploying to the main code base.  We should attempt to use new feature deployment as an opportunity to develop suitable test cases.  In particular, we need additional development environment tables to run 'diffs' against.  I.e. we have a stable set of data, make sure that the tables we generate are not changing in unexpected ways.  

This is a point of ongoing development.  