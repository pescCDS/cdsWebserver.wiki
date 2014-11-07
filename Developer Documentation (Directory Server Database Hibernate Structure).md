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

OrganizationDirectory SQL

OrganizationDirectory Hibernate


Contact SQL

Contact Hibernate


Credential SQL

Credential Hibernate

