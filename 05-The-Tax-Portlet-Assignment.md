Create a new Portlet called **TaxPortlet** in a new 'Liferay Plugin' project called **RevenueServiceApp**.

You will need to place the following entries in the web.xml file. Make sure this is placed inside the web-app tag so your code remains well formed. You may have a different display-name

`	<display-name>Roshambo</display-name>`
	`<context-param>`
		`<param-name>fedrate</param-name>`
		`<param-value>35</param-value>`
	`</context-param>`
	`<context-param>`
		`<param-name>regionname</param-name>`
		`<param-value>state</param-value>`
	`</context-param>`
		`<context-param>`
		`<param-name>country</param-name>`
		`<param-value>USA</param-value>`
	`</context-param>`


You will also need the following entered into the appropriate spot in your portlet.xml file:

`		<portlet-name>OhioTaxPortlet</portlet-name>`
		`<portlet-class>com.mcnz.tax.TaxPortlet</portlet-class>`
		`<init-param>`
			`<name>wps.markup</name>`
			`<value>html</value>`
		`</init-param>`
		`<init-param>`
			`<name>regionalrate</name>`
			`<value>8</value>`
		`</init-param>`
		`<expiration-cache>0</expiration-cache>`
		`<supports>`
			`<mime-type>text/html</mime-type>`
			`<portlet-mode>view</portlet-mode>`
			`<portlet-mode>edit</portlet-mode>`
		`</supports>`
		`<supported-locale>en</supported-locale>`
		`<resource-bundle>com.mcnz.tax.ohio.nl.TaxPortletResource</resource-bundle>`
		`<portlet-info>`
			`<title>OhioTaxPortlet</title>`
		`</portlet-info>`
		`<portlet-preferences>`
			`<preference>`
				`<name>tfa</name>`
				`<value>10000</value>`
				`<read-only>true</read-only>`
			`</preference>`
		`</portlet-preferences>`
	`</portlet>`

`		<portlet>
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
			</preference>
		</portlet-preferences>


	</portlet>`

Your doView method will need to pull this data into it as it runs. 