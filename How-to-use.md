Call the 'JsTester' (jstester package) class 'runtestsAndGetErrors' function.

Your js files must be on classpath (e.g. in the resources folder).

###Example test_js.js file (e.g.: src/test/resources/javascript/test.js)
<pre>
var ExampleTest = TestCase('ExampleTest');

ExampleTest.prototype.test = function() {
  assertEquals(3, 3);
};
</pre>

###Example SimpleTest.java file

<pre>
import static jstester.JsTester.runtestsAndGetErrors;
import static org.junit.Assert.assertTrue;

import java.io.IOException;

import javax.script.ScriptException;

import org.junit.Test;

public class SimpleTest {

  @Test
  public void runJsTests() throws IOException, ScriptException {
    String testFile = "javascript.test_js";
    assertTrue(runtestsAndGetErrors(testFile).equals(""));
  }
}
</pre>