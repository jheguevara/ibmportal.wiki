Create a new Portlet called **com.mcnz.tax.TaxPortlet** in a new 'Liferay Plugin' project called **RevenueServiceApp**. Create the portlet with both a doView, processAction and **doEdit **method

You will need to place the following entries in the web.xml file. Make sure this is placed inside the web-app tag so your code remains well formed. You may have a different display-name

	<display-name>Roshambo</display-name>
	<context-param>
		<param-name>fedrate</param-name>
		<param-value>35</param-value>
	</context-param>
	<context-param>
		<param-name>regionname</param-name>
		<param-value>state</param-value>
	</context-param>
		<context-param>
		<param-name>country</param-name>
		<param-value>USA</param-value>
	</context-param>


You will also need the following entered into the appropriate spot in your portlet.xml file. Make sure hte portlet-class matches the name and package of the class you created (com.mcnz.tax.TaxPortlet):

		<portlet>
		<portlet-name>FloridaTaxPortlet</portlet-name>
		<portlet-class>com.mcnz.tax.TaxPortlet</portlet-class>
		<init-param>
			<name>wps.markup</name>
			<value>html</value>
		</init-param>
		<init-param>
			<name>regionalrate</name>
			<value>10</value>
		</init-param>
		<expiration-cache>0</expiration-cache>
		<supports>
			<mime-type>text/html</mime-type>
			<portlet-mode>view</portlet-mode>
			<portlet-mode>edit</portlet-mode>
		</supports>
		<supported-locale>en</supported-locale>
		<resource-bundle>com.mcnz.tax.utah.nl.TaxPortletResource</resource-bundle>
		<portlet-info>
			<title>FloridaTaxPortlet</title>
		</portlet-info>
		<portlet-preferences>
			<preference>
				<name>tfa</name>
				<value>5000</value>
				<read-only>true</read-only>		
                <portlet-name>OhioTaxPortlet</portlet-name>
		<portlet-class>com.mcnz.tax.TaxPortlet</portlet-class>
		<init-param>
			<name>wps.markup</name>
			<value>html</value>
		</init-param>
		<init-param>
			<name>regionalrate</name>
			<value>8</value>
		</init-param>
		<expiration-cache>0</expiration-cache>
		<supports>
			<mime-type>text/html</mime-type>
			<portlet-mode>view</portlet-mode>
			<portlet-mode>edit</portlet-mode>
		</supports>
		<supported-locale>en</supported-locale>
		<portlet-info>
			<title>OhioTaxPortlet</title>
		</portlet-info>
		<portlet-preferences>
			<preference>
				<name>tfa</name>
				<value>10000</value>
				<read-only>true</read-only>
			</preference>
		</portlet-preferences>
	</portlet>
	<portlet>
		<portlet-name>UtahTaxPortlet</portlet-name>
		<portlet-class>com.mcnz.tax.TaxPortlet</portlet-class>
		<init-param>
			<name>wps.markup</name>
			<value>html</value>
		</init-param>
		<init-param>
			<name>regionalrate</name>
			<value>10</value>
		</init-param>
		<expiration-cache>0</expiration-cache>
		<supports>
			<mime-type>text/html</mime-type>
			<portlet-mode>view</portlet-mode>
			<portlet-mode>edit</portlet-mode>
		</supports>
		<supported-locale>en</supported-locale>
		<portlet-info>
			<title>UtahTaxPortlet</title>
		</portlet-info>
		<portlet-preferences>
			<preference>
				<name>tfa</name>
				<value>5000</value>
				<read-only>true</read-only>
			</preference>
		</portlet-preferences>

	</portlet>
		<portlet>
		<portlet-name>FloridaTaxPortlet</portlet-name>
		<portlet-class>com.mcnz.tax.TaxPortlet</portlet-class>
		<init-param>
			<name>wps.markup</name>
			<value>html</value>
		</init-param>
		<init-param>
			<name>regionalrate</name>
			<value>10</value>
		</init-param>
		<expiration-cache>0</expiration-cache>
		<supports>
			<mime-type>text/html</mime-type>
			<portlet-mode>view</portlet-mode>
			<portlet-mode>edit</portlet-mode>
		</supports>
		<supported-locale>en</supported-locale>
		<portlet-info>
			<title>FloridaTaxPortlet</title>
		</portlet-info>
		<portlet-preferences>
			<preference>
				<name>tfa</name>
				<value>5000</value>
				<read-only>true</read-only>
			</preference>
		</portlet-preferences>
	</portlet>

Your doView method will need to pull this data into it as it runs. 


		PortletContext context = this.getPortletContext();
		PortletConfig config = this.getPortletConfig();

		String fedRate = ???.getInitParameter("fedrate");
		String regionName = ???.getInitParameter("regionname");
		String country = ???.getInitParameter("country");
		
		String regionalRate = ???.getInitParameter("regionalrate");
                String income = request.getPreferences().getValue("income", "0");

The portlet, when it runs, should display something like:

Your income was: 110000
Your TFSA deposit was 1000
Your taxable income is: 100000
The fed rate is: 35%
The regional rate for you is: 10%
You owen: $45,000

When completed, up your game by adding an edit.jsp file to the application and use this to update a user's income in their preferences. The edit.jsp should have a link that takes the user back to the render view of the portlet.




