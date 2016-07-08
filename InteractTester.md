Welcome to the InteractTester wiki!

# Overview

This project is aimed to facilitate automatic testing of the IBM Interact product. The existing test utility provided with the product (admin.jsp) can quickly become cumbersome to use due to the layout of the web form. Instead of using that web form, this allows a developer to define an XML file(s) to test scenarios.


## Executing Test

First, Refer to _Unit Test Definition_ if you haven't already done so.

Once you have a Unit Test defined, you are now ready to execute your unit test. The command syntax is as follows:

    net.amberleaf.interact.InteractUT <ENV> <TestName>

For example, my unit test is defined in the file utest-2_01_01.xml. Executing this against the test runtime, my command would be:

    net.amberleaf.interact.InteractUT TEST utest-2_01_01

The full command with the required classpath is:

    java -cp ".\InteractUT.jar;.\log4j-1.2.16.jar;.\interact_client.jar" net.amberleaf.interact.InteractUT TEST utest-2_01_1

# Configuration

## Environment Settings
All environment specific settings are defined within the InteractUT.properties file. This is located within the InteractUT.jar. Additionally, the log4j.properties file defines logging levels.

_InteractUT.properties_

The following properties are available:
* _xml.sourceDir_ This is the source directory for all unit tests.
* _interact.testurl_ This is the test url to be used when specifying the TEST environment in the command. It can be set to the test runtime or any other runtime within your environment
* _interact.url_ This is the production url to be used when specifying the PROD environment in the command.

## Unit Test Definition
All unit tests are defined within XML files as part of a larger unit definition. The XML structure for the definition is as follows:

    <?xml version="1.0" encoding="UTF-8"?>
    <unitDefinition>
        <offerId></offerId>
	<interactionChannel></interactionChannel>
	<sessionId></sessionId>
	<audienceName></audienceName>
	<audience>
		<param name="" type="" value="" /> 
	</audience>
	<description></description>
	<tests>
		<unitTest>
			<interactionPoint></interactionPoint>
			<params>
				<param name="" type="" value="" /> 
				<param name="UACIExecuteFlowchartByName" type="string" value="OfferSelection" />
			</params>
			<assertOffer>false</assertOffer>
		</unitTest>
	</tests>
    </unitDefinition>