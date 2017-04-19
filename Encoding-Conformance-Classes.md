This page provides the information about hoe to encode conformance classes in OGC tests.

We have to do some configuration in the CTL and TestNG tests which are used by the teamengine to understand whether is it conformance class or not and which is basic conformance class etc.

Following are steps to represent the conformance class(CC) and basic conformance class in tests:

# Configuration in CTL test

* To represent the conformance class and basic conformance class we need to add two attributes i.e. **`isConformanceClass`** and **`isBasic`**.

  * ### isConformanceClass: 
  By using this attribute we are making a particular test as conformance class, just we need to add an attribute with its value. 
  Please refer below example.
  * ### isBasic: 
  By using this attribute we can mark a test as basic conformance class.
  Please refer below example.

* For Example:

  <ctl:test name="ex:basic-main" isConformanceClass="true" isBasic="true">
  ......
  ...... 
  </ctl:test>

**Note:**

  1. If the test is CC but not basic CC then the value of isBasic="false".
  2. If the test is not CC as well as basic CC then there is no need add above attribute for that test.

**Important note:** 
  All the conformance class test should be at the main.ctl file means the place whether our starting point of the test from the ctl test.



# Configuration in TestNG tests

The TestNG test already has the representation of conformance class, just we need to add configuration to represent the basic conformance class.

* Following configuration is used to represent the basic CC in TestNG test:

  * We have to add a snippet in the config.xml of the TestNG test under the **`suite`** element.

  * **Example:**
   ```
         <conformanceClasses>
           <conformanceClass>GML Documents</conformanceClass>
         </conformanceClasses>
   ```
We have to place the basic conformance class name here `<conformanceClass>Basic conformance class name</conformanceClass>`.


After this changes the teamengine will generate earl report and display the HTML report accordingly. 
