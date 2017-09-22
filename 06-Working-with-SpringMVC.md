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

Move your JSP files into a folder name \jsp\view under WEB-INF

Need to make sure we have the file: /WEB-INF/spring/orthoclinical-cameron-portlet.xml
