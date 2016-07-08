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

The elements are defined as follows:
* _offerId_ This should be set to the Offer Name that is expected to be returned as part of this test. The validation will do a case-sensitive compare of this value. An offer match is determined by the retrieved offer name containing the value set as _offerId_.
* _interactionChannel_ This is set to the appropriate Interaction Channel being tested within Interact.
* _sessionId_ This is the session id to use for the test.
* _audienceName_ This is the audience name to use for the test, which is also defined as part of the Interaction Channel.
* _audienceName|param_ This child element(s) define the audience key used for the test. The value must exist in the underlying profile table defined for the audience in the Interaction Channel.
* _description_ User friendly description of the test (optional)
* _tests_ One or more unit tests to execute as part of the Unit Definition
* _unitTest_ A specific unit test
* _unitTest|interactionPoint_ The InteractionPoint to use for the specific unit test to validate an offer assigned to that Interaction Point.
* _unitTest|params_ Parameters to supply for running the test, such as including key values as they correspond to the underlying profile table.
* _assertOffer_ Values 'true' or 'false'. If True, asserts that the offer should be available. If false, asserts that the offer should not be available.

All `param` elements comprise of the following attributes:
* _name_ This is the name of the attribute, which would correspond with the profile table's column name.
* _type_ This is the datatype of the attribute, with possible values: string, numeric, date. Date values are expected to be in the format _MM/dd/yyyy_.
* _value_ The desired value for the parameter.

As an example, the following defines a unit test from a prior run.

    <?xml version="1.0" encoding="UTF-8"?>
    <unitDefinition>
	<offerId>4175</offerId>
	<interactionChannel>WebSite_PROD</interactionChannel>
	<sessionId>1234</sessionId>
	<audienceName>Customer</audienceName>
	<audience>
		<param name="CustomerId" type="numeric" value="-1" />
	</audience>
	<description>Offer 4175 validation<description>
	<tests>
		<unitTest>
			<interactionPoint>Homepage</interactionPoint>
			<description>Age less than 20 get offer</description>
			<params>
			  <param name="var_1_50" type="numeric" value="25" />
			</params>
			<assertOffer>true</assertOffer>
		</unitTest>
		<unitTest>
			<interactionPoint>BannerGrid</interactionPoint>
			<description>Age less than 20 get no offer</description>
			<params>
			  <param name="VAR_1_50" type="numeric" value="29" />
			</params>
			<assertOffer>false</assertOffer>
		</unitTest>
	</tests>
    </unitDefinition>

For this example above, the following is defined:

1. We are confirming the presence/absence of offer whose name starts with 4175
2. The Interact interaction channel called for this test is named 'Website_PROD'
3. The audience used is named 'Customer'
4. We are using the audience id -1, which for this environment is our anonymous user
5. We are conducting two separate unit tests. 

* Unit test 1 asserts that an offer is returned with a name starting with '4175' for the 'Homepage' interaction point.
* Unit test 2 asserts that an offer is _not_ returned with a name starting with '4175' for the 'BannerGrid' interaction point.

Also, for both tests, we are overriding the profile table's value for 'VAR_1_50' with our own supplied value. This allows the test to confirm membership to the appropriate segment without requiring the data to be staged.