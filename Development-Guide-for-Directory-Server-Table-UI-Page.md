Development guide on creating a web page manager for a directory server database table. A page will be able to view the records in the table, add new ones, modify and remove existing ones.

First we need a database table. For this example, we will use the organization_directory table.
```sql
CREATE TABLE `organization_directory` (
  `directory_id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'Primary Key',
  `organization_id` varchar(35) NOT NULL COMMENT 'Unique Identifier that represents an organization, for a given organization id type',
  `organization_id_type` varchar(10) NOT NULL COMMENT 'The code that qualifies the organization id',
  `organization_name` varchar(60) NOT NULL COMMENT 'Fully Qualified name of the Organization',
  `organization_subcode` varchar(50) DEFAULT NULL COMMENT 'Further refinement of the delivery location. Ex, department\n(Math, Science)',
  `organization_entity_code` tinyint(2) DEFAULT NULL COMMENT 'Entity Code: 0 - UNDEFINED, 1 - INSTITUTION, 2 - ACADEMIC AGENCY, 3 - SERVICE PROVIDER, ...',
  `organization_ein` varchar(11) NOT NULL COMMENT 'Employer Identification Number (EIN) is also known as a Federal Tax Identification Number, and is used to identify a business entity',
  `organization_site_url` varchar(255) NOT NULL COMMENT 'Web Site address of organization',
  `description` text,
  `terms_of_use` text NOT NULL COMMENT 'Rules which one must agree to abide by in order to use a service. Terms of service can also be merely a disclaimer, especially regarding the use of websites.',
  `privacy_policy` text NOT NULL COMMENT 'A statement that discloses some or all of the ways a party gathers, uses, discloses and manages a customer or client''s data.',
  `created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Created Time',
  `modified_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Last Updated Time',
  PRIMARY KEY (`directory_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Next, there needs to be a XML element in the EdExchangeEnvelope_v1.0.7.xsd file. This element will be converted to a JAVA class at build time. The element will need sub-elements that should match the column names in the database table as well as the types.

```xml
<xs:complexType name="Organization">
     <xs:sequence>
         <xs:element name="directory_id" type="xs:positiveInteger"/>
         <xs:element name="organization_id" type="xs:string" />
         <xs:element name="organization_id_type" type="xs:string" />
         <xs:element name="organization_name" type="xs:string" />
         <xs:element name="organization_subcode" type="xs:string" />
         <xs:element name="organization_entity_code" type="xs:string" />
         <xs:element name="organization_ein" type="xs:int" />
         <xs:element name="organization_site_url" type="xs:string" />
         <xs:element name="description" type="xs:string" />
         <xs:element name="terms_of_use" type="xs:string" />
         <xs:element name="privacy_policy" type="xs:string" />
         <xs:element name="created_time" type="xs:dateTime" />
         <xs:element name="modified_time" type="xs:dateTime" />
     </xs:sequence>
</xs:complexType>
```

Now we need a hibernate mapping file to link the Java Class that will be created from the xml file, and the database table. We will create a file named organization.hbm.xml in the directoryServer/src/main/resources/hmappings directory. The `name` attributes of each `property` element will need to be the field name that `xjc` converted the xml `xs:element name` attribute to. This means that for the property that would map the `<xs:element name="organization_id" type="xs:string"/>` and the `organization_id` database column, the mapping property name attributes will be `organizationId` because `xjc` would have stripped the underscore and made the 'i' uppercase to fit common java/bean naming schemes.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD//EN" "http://www.hibernate.org/dtd/hibernate-mapping-3.0.dtd">

<hibernate-mapping package="org.pesc.edexchange.v1_0">
	<class name="Organization" table="organization_directory" catalog="pesc_edexchange">
		<meta attribute="class-description">
			This table is derived from the Organization schema defined in EdExchangeEnvelope_v1.0.7.xsd
		</meta>
		<id name="directoryId" type="int" column="directory_id">
			<generator class="native" />
		</id>
		<property name="organizationId" column="organization_id" not-null="true" type="string" />
		<property name="organizationIdType" column="organization_id_type" not-null="true" type="string" />
		<property name="organizationName" column="organization_name" not-null="true" type="string" />
		<property name="organizationSubcode" column="organization_subcode" type="string" />
		<property name="organizationEntityCode" column="organization_entity_code" type="integer" />
		<property name="organizationEin" column="organization_ein" not-null="true" type="string" />
		<property name="organizationSiteUrl" column="organization_site_url" not-null="true" type="string" />
		<property name="description" column="description" type="string" />
		<property name="termsOfUse" column="terms_of_use" not-null="true" type="string" />
		<property name="privacyPolicy" column="privacy_policy" not-null="true" type="string" />
		<property name="createdTime" column="created_time" type="timestamp" update="false" insert="false" generated="always" />
		<property name="modifiedTime" column="modified_time" type="timestamp" update="false" insert="false" generated="always" />
	</class>
</hibernate-mapping>
```

Now we need to edit the directoryServer/src/main/resources/hibernate.cfg.xml file to add a mapping element to the newly created organizations.hbm.xml file

```xml
...
<mapping resource="hmappings/organization.hbm.xml" />
...
```

What we've done so far will allow us to use the hibernate session to interact with the organization_directory table. Now let's go to work on the web front-end side of things.
Create a .html file in the directoryServer/src/main/webapp/WEB-INF/templates directory. We are using the Thymeleaf template system so the first part of the document should look like this:

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">
<head th:replace="layout/resources :: resourceHead (title=#{title.organizations})">
    <title th:text="#{title.organizations}">Organizations Page</title>
    <meta http-equiv="Content-Type" charset="utf-8" content="text/html; charset=UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="stylesheet" href="../../resources/css/bootstrap.min.css" th:href="@{/resources/css/bootstrap.min.css}" />
    <link rel="stylesheet" href="../../resources/css/bootstrap-theme.min.css" th:href="@{/resources/css/bootstrap-theme.min.css}" />
    <link rel="stylesheet" href="../../resources/css/jquery.dataTables.min.css" th:href="@{/resources/css/jquery.dataTables.min.css}" />
</head>
<body>
	<div class="container-fluid">
		<div th:replace="layout/nav :: layoutNav"></div>
        
        <div class="page-header">
        	<h1 th:text="#{title.organizations}">Page Title</h1>
        </div>
    	
        <div id="orgView"></div>
    
    	<div th:replace="layout/footer :: layoutFooter"></div>
    </div>
	<th:block th:replace="layout/resources :: resourceScripts"></th:block>
    <script th:inline="javascript">

    </script>
</body>
</html>
```

The structure of the templates and their resources has already been set up. Feel free to look at the Thymeleaf documentation and the templates/layout html pages to get a sense of how the templates work.
In this page we use a message reference to `title.organizations`, so we need to add that to our /src/main/resources/messages/messages.properties file.

```
...
title.organizations=[Organizations]
```

Now we need to add some javascript in the `<script th:inline="javascript">` tag:

```javascript
// create a new DataTableView populated with organization meta data
		var dtView;
		
		$(document).ready(function(e){
			dtView = new DataTableView({
				'dataClass':'Organization',
				'webServiceUrl':/*[[ @{/services/rest} ]]*/'/services/rest',
				'table':{
					'name':'organizations',
					'primaryKey':'directoryId',
					'defaultColumnOrder':[[1,'asc']],
					'columns':[
						{'data':'directoryId', 'name':'directoryId', 'type':'int', 'title':'', 'visible':false, 'cfexclude':true, 'controlType':'hidden'},
						{'data':'organizationId', 'name':'organizationId', 'type':'varchar', 'title':'Id', 'controlType':'text'},
						{'data':'organizationIdType', 'name':'organizationIdType', 'type':'varchar', 'title':'Id Type', 'controlType':'text'},
						{'data':'organizationName', 'name':'organizationName', 'type':'varchar', 'title':'Name', 'controlType':'text'},
						{'data':'organizationSubcode', 'name':'organizationSubcode', 'type':'varchar', 'title':'Sub Code', 'required':false, 'controlType':'text'},
						{'data':'organizationEntityCode', 'name':'organizationEntityCode', 'type':'tinyint', 'title':'Entity Code', 'required':false, 'controlType':'spinbox'},
						{'data':'organizationEin', 'name':'organizationEin', 'type':'varchar', 'title':'EIN', 'controlType':'text'},
						{'data':'organizationSiteUrl', 'name':'organizationSiteUrl', 'type':'varchar', 'title':'Site URL', 'controlType':'text'},
						{'data':'description', 'name':'description', 'type':'text', 'title':'Description', 'visible':false, 'required':false, 'controlType':'textarea'},
						{'data':'termsOfUse', 'name':'termsOfUse', 'type':'text', 'title':'Terms of Use', 'visible':false, 'controlType':'textarea'},
						{'data':'privacyPolicy', 'name':'privacyPolicy', 'type':'text', 'title':'Privacy Policy', 'visible':false, 'controlType':'textarea'},
						{'data':'createdTime', 'name':'createdTime', 'type':'timestamp', 'title':'Created', 'disabled':true, 'required':false, 'controlType':'text'},
						{'data':'modifiedTime', 'name':'modifiedTime', 'type':'timestamp', 'title':'Modified', 'disabled':true, 'required':false, 'controlType':'text'}
					]
				}
			});
			$('#orgView').replaceWith(dtView.$el);
		});
```

The main idea with these pages is that it has a DataTable with rows from the database table. There is a button for adding a new record, and buttons for editing and removing an existing record. When the add or edit record button is clicked, a form is presented to the user for them to enter or modify the record's data. The DataTable is configured to populate itself with an ajax call to a server-side web service. The web service has the ability to handle column; filtering, sorting, and paging of results. The same web service end point has a REST structure such as:

* /services/rest/organizations/save
* /services/rest/organizations/remove

The save end point handles creating and editing records, while the remove is only for deleting. The CXF REST service does an excellent job of marshaling JSON data into JAVA classes. For any of the actions (save,remove), an Organization object should be sent to the web service. This keeps with the same SOAP method practices.

Now create a data access object class. This class will be instantiated in the application context and have static methods so our web service class can use it. Basically it's a helper class to keep the web service class code from becoming unmanageable.

```java
package org.pesc.edexchange.v1_0.dao;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.hibernate.Session;
import org.pesc.cds.webservice.service.HibernateUtil;
import org.pesc.edexchange.v1_0.Organization;

public class OrganizationsDao {
	private static final Log log = LogFactory.getLog(OrganizationsDao.class);
	
	// save Organization
	public static Organization save(Organization org) {
		Organization retOrg = null;
		try {
			if(HibernateUtil.getSessionFactory().isClosed()) {
				HibernateUtil.getSessionFactory().openSession();
			}
			Session session = HibernateUtil.getSessionFactory().getCurrentSession();
			session.beginTransaction();
			
			// save organization to persistence layer
			session.saveOrUpdate(org);
			
			// load the saved organization into the return variable
			retOrg = (Organization)session.load(Organization.class, org.getDirectoryId());
			
			session.getTransaction().commit();
			
		} catch(Exception ex) {
			log.debug(ex.getMessage());
			HibernateUtil.getSessionFactory().getCurrentSession().getTransaction().rollback();
		}
		return retOrg;
	}
	
	// remove Organization
	public static void remove(Organization org) {
		try {
			if(HibernateUtil.getSessionFactory().isClosed()) {
				HibernateUtil.getSessionFactory().openSession();
			}
			Session session = HibernateUtil.getSessionFactory().getCurrentSession();
			session.beginTransaction();
			
			// load the Organization from the persistence layer and then delete it
			Organization remOrg = (Organization)session.load(Organization.class, org.getDirectoryId());
			session.delete(remOrg);
			
			session.getTransaction().commit();
			
		} catch(Exception ex) {
			log.debug(ex.getMessage());
			HibernateUtil.getSessionFactory().getCurrentSession().getTransaction().rollback();
		}
	}
}
```

The REST web service class is the RestWebServiceImpl.java file in the `org.pesc.cds.webservice.service` package. We need to add 2 functions for the save and remove ajax REST web services.

```java
...
// Organizations
@Path("/organizations/save/")
@POST
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public Organization saveOrganization(@JsonProperty Organization org) {
	// TODO validate organization object
	log.debug(org);
	
	//save organization object to persistence layer
	Organization retOrg = OrganizationsDao.save(org);
	log.debug(retOrg);
	return retOrg;
}

@Path("/organizations/remove/")
@POST
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public void removeOrganization(@JsonProperty Organization org) {
	log.debug(org);
	
	//remove organization object from persistence layer
	OrganizationsDao.remove(org);
}
...
```

