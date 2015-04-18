You can write log messages into your js sources (main or test).

For example:

Js test code:
<pre>
var LogTest = TestCase('LogTest');

LogTest.prototype.testLog = function() {
  <b>console.log('this is a log message...')</b>;
};
</pre>

Java test code:
<pre>
@Test
public void testLog() throws IOException, ScriptException {
  String testFile = "[test file name]";
  JsTestPluginAggregator aggregator = JsTestPluginAggregator.empty();
  runTestsAndGetErrors(aggregator, testFile);
  String expected = "this is a log message...\n";
  assertEquals(expected, <b>aggregator.getDefault().getLog()</b>);
}
</pre>