<h2>SecurityGuard - the API to prevent the execution of malicious code</h2>

Any interpreted language have a common issue of unknown source code that can be malicious code. For example, supose that you're using BeanShell to make an AWS Lambda competitor, where you let your users create Java code and run it, how do you know that the user code isn't malicious ? How do you know that it won't have any bad effect, like stopping the entire server or making dump of server files, including the application source code ? To solve that we have **SecurityGuard**, the API to prevent the execution of malicious code.

<h2>Basic structure exampĺe</h2>

In code, **SecurityGuard** is just an interface to be implemented and added into `bsh.Interpreter`

Note: the example bellow is just an basic example, it don't prevent the execution of anything!

```java
import bsh.Interpreter;
import bsh.security.SecurityGuard;

public class Main {

    public static void main(String[] args) throws Throwable {

        // This is your implementation of SecurityGuard
        class MySecurityGuard implements SecurityGuard {}

        // Add your SecurityGuard to be used by the Interpreter
        Interpreter.mainSecurityGuard.add(new MySecurityGuard());

        // Create an interpreter instance an evaluate the code
        Interpreter interpreter = new Interpreter();
        interpreter.eval("... code to be evaluated");

    }
    
}
```

<h2>How prevent the execution of malicious code</h2>

In the given example above, `MySecurityGuard` has no validation, so it don't prevent the execution of anything, then, how can we do that ?

As spoke in the begin, `SecurityGuard` is just an interface to be implemented, all members of this interface are used to validate the execution of some specific thing, then we have those possibilities:

<h3>Prevent from creating an object</h3>

SecurityGuard:
```java
import java.util.List;
import bsh.security.SecurityGuard;

class MySecurityGuard implements SecurityGuard {

    @Override
    public boolean canConstruct(Class<?> _class, Object[] args) {
        if (List.class.isAssignableFrom(_class))
            return false; // Note: can't create the object if it's going to be a List
        return true;
    }

}
```

BeanShell code:
```bsh
import java.util.*;

var myMap = new HashMap(); // No problem creating a HashMap
var myList = new ArrayList(); // SecurityError: Can't call this construct: new java.util.List();
```

<h3>Prevent from invoking a method</h3>

import java.util.List;
import bsh.security.SecurityGuard;

class MySecurityGuard implements SecurityGuard {

    @Override
    public boolean canInvokeMethod(Object thisArg, String methodName, Object[] args) {
        if (thisArg instanceof List && methodName.equals("size"))
            return false; // Note: can't call the method '.size()' of a List
        return false;
    }

}
```

BeanShell code:
```bsh
import java.util.*;

var myList = new ArrayList();

myList.add("Hello");
myList.add("World");
myList.size(); // SecurityError: Can't invoke this method: java.util.ArrayList.size();
```

<h3>Prevent from invoking an static method</h3>
<h3>Prevent from invoking a local method</h3>
<h3>Prevent from invoking a super method</h3>
<h3>Prevent from getting a field</h3>
<h3>Prevent from getting a static fieldh3>
<h3>Prevent from extending a class</h3>
<h3>Prevent from implementing an interface</h3>