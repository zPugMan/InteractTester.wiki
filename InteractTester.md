Welcome to the InteractTester wiki!

# Overview

This project is aimed to facilitate automatic testing of the IBM Interact product. The existing test utility provided with the product (admin.jsp) can quickly become cumbersome to use due to the layout of the web form. Instead of using that web form, this allows a developer to define an XML file(s) to test scenarios.


## Executing Test

First, Refer to _Defining the Unit Test_ if you haven't already done so.

Once you have a Unit Test defined, you are now ready to execute your unit test. The command syntax is as follows:

    net.amberleaf.interact.InteractUT <ENV> <TestName>

For example, my unit test is defined in the file utest-2_01_01.xml. Executing this against the test runtime, my command would be:

    net.amberleaf.interact.InteractUT TEST utest-2_01_01

The full command with the required classpath is:

    java -cp ".\InteractUT.jar;.\log4j-1.2.16.jar;.\interact_client.jar" net.amberleaf.interact.InteractUT TEST utest-2_01_1