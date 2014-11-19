## Directory Server Database Structure

### DocumentFormat SQL
```sql
CREATE TABLE `document_format` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `format_name` varchar(10) NOT NULL COMMENT 'Primary Key',
  `format_description` text,
  `format_inuse_count` tinyint(2) NOT NULL COMMENT 'Used for tracking format support',
  `created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Created Time',
  `modified_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Last Updated Time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### DocumentFormat XML
```xml
<xs:element name="DocumentFormat" type="EdEx:DocumentFormat" />
<xs:complexType name="DocumentFormat">
	<xs:sequence>
		<xs:element name="id" type="xs:unsignedShort" />
		<xs:element name="format_name" type="xs:string" />
		<xs:element name="format_description" type="xs:string" />
		<xs:element name="format_inuse_count" type="xs:int" />
		<xs:element name="created_time" type="xs:dateTime" />
		<xs:element name="modified_time" type="xs:dateTime" />
	</xs:sequence>
</xs:complexType>
```

### DocumentFormat Hibernate
```xml
<hibernate-mapping package="org.pesc.edexchange.v1_0">
	<class name="DocumentFormat" table="document_format" catalog="pesc_edexchange">
		<meta attribute="class-description">
			This table is derived from the DocumentFormat schema defined in EdExchangeEnvelope_v1.0.7.xsd
		</meta>
		<id name="id" column="id" type="integer">
			<generator class="identity" />
		</id>
		<property name="formatName" column="format_name" not-null="true" type="string" length="10" />
		<property name="formatDescription" column="format_description" type="string" />
		<property name="formatInuseCount" column="format_inuse_count" type="integer" />
		<property name="createdTime" column="created_time" type="timestamp" update="false" insert="false" generated="always" />
		<property name="modifiedTime" column="modified_time" type="timestamp" update="false" insert="false" generated="always" />
	</class>
</hibernate-mapping>
```


### EntityCode SQL
```sql
CREATE TABLE `organization_entity_code` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `entity_code` tinyint(2) NOT NULL COMMENT 'Primary Key',
  `description` text NOT NULL,
  `created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Created Time',
  `modified_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Last Updated Time',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### EntityCode XML
```xml
<xs:element name="EntityCode" type="EdEx:EntityCode" />
<xs:complexType name="EntityCode">
	<xs:sequence>
		<xs:element name="id" type="xs:unsignedShort" />
		<xs:element name="entity_code" type="xs:int" />
		<xs:element name="description" type="xs:string" />
		<xs:element name="created_time" type="xs:dateTime" />
		<xs:element name="modified_time" type="xs:dateTime" />
	</xs:sequence>
</xs:complexType>
```
### EntityCode Hibernate
```xml
<hibernate-mapping package="org.pesc.edexchange.v1_0">
	<class name="EntityCode" table="organization_entity_code" catalog="pesc_edexchange">
		<meta attribute="class-description">
			This table is derived from the EntityCode schema defined in EdExchangeEnvelope_v1.0.7.xsd
		</meta>
		<id name="id" column="id" type="integer">
			<generator class="identity" />
		</id>
		<property name="entityCode" column="entity_code" type="integer" not-null="true" />
		<property name="description" column="description" not-null="true" type="string" />
		<property name="createdTime" column="created_time" type="timestamp" update="false" insert="false" generated="always" />
		<property name="modifiedTime" column="modified_time" type="timestamp" update="false" insert="false" generated="always" />
	</class>
</hibernate-mapping>
```

### OrganizationDirectory SQL
```sql
CREATE TABLE `organization_directory` (
  `directory_id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Primary Key',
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
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8;
```

### OrganizationDirectory XML
```xml
<xs:element name="Organization" type="EdEx:Organization" />
<xs:complexType name="Organization">
   <xs:sequence>
       <xs:element name="directory_id" type="xs:positiveInteger"/>
       <xs:element name="organization_id" type="xs:string" />
       <xs:element name="organization_id_type" type="xs:string" />
       <xs:element name="organization_name" type="xs:string" />
       <xs:element name="organization_subcode" type="xs:string" />
       <xs:element name="organization_entity_code" type="xs:int" />
       <xs:element name="organization_ein" type="xs:string" />
       <xs:element name="organization_site_url" type="xs:string" />
       <xs:element name="description" type="xs:string" />
       <xs:element name="terms_of_use" type="xs:string" />
       <xs:element name="privacy_policy" type="xs:string" />
       <xs:element name="created_time" type="xs:dateTime" />
       <xs:element name="modified_time" type="xs:dateTime" />
   </xs:sequence>
</xs:complexType>
```

### OrganizationDirectory Hibernate
```xml
<hibernate-mapping package="org.pesc.edexchange.v1_0">
	<class name="Organization" table="organization_directory" catalog="pesc_edexchange">
		<meta attribute="class-description">
			This table is derived from the Organization schema defined in EdExchangeEnvelope_v1.0.7.xsd
		</meta>
		<id name="directoryId" type="java.lang.Integer" column="directory_id">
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

Contact SQL

Contact Hibernate


Credential SQL

Credential Hibernate

