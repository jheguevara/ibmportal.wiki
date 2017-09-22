Take a look here for files:

https://www.dropbox.com/sh/1ndq7kle4dzyzb3/AACH4ixBUKCEN54CbS9oxSo2a?dl=0

Find the index(1).jsp page that looks like this:

https://www.dropbox.com/s/2297wxla3uy5ukc/index%20%281%29.jsp?dl=0

<%@ taglib uri="http://java.sun.com/portlet_2_0" prefix="portlet"%>
<%@ taglib uri="http://java.sun.com/jstl/core_rt" prefix="c"%>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jstl/fmt" %>
<portlet:defineObjects /> 


<c:set var="ns" scope="page" value="${renderResponse.getNamespace()}" /> 
<c:set var="cp" scope="page" value="${renderRequest.getContextPath()}" />

      
Cameron's Spring Portlet on view index

<p>Would you like to play a game?</p>

<a href='<portlet:renderURL><portlet:param name="flow" value="yestogame"/></portlet:renderURL>'>Yes</a>
 | 
<a href='<portlet:renderURL ><portlet:param name="flow" value="notogame"/></portlet:renderURL>'>No</a>

Then bring the controller into your application.

https://www.dropbox.com/s/jtkzyevilmbwcit/PortletController.java?dl=0

After creating a JSP and PortletController, you need to update the portlet.xml file

'
<?xml version="1.0"?>

<portlet-app xmlns="http://java.sun.com/xml/ns/portlet/portlet-app_2_0.xsd"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://java.sun.com/xml/ns/portlet/portlet-app_2_0.xsd http://java.sun.com/xml/ns/portlet/portlet-app_2_0.xsd"
	version="2.0">
	<portlet>
		<portlet-name>orthoclinical-spring-portlet</portlet-name>
		<display-name>orthoclinical-spring-portlet</display-name>
		<portlet-class>org.springframework.web.portlet.DispatcherPortlet</portlet-class>
		<init-param>
			<name>contextConfigLocation</name>
			<value>/WEB-INF/spring/orthoclinical-cameron-portlet.xml</value>
		</init-param>
		<expiration-cache>0</expiration-cache>
		<supports>
			<mime-type>text/html</mime-type>
			<portlet-mode>view</portlet-mode>
		</supports>
		<portlet-info>
			<title>orthoclinical-spring-portlet</title>
			<short-title>orthoclinical-spring-portlet</short-title>
			<keywords>orthoclinical-spring-portlet</keywords>
		</portlet-info>
	</portlet>

</portlet-app>'