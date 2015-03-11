#JAXB Annotations Plugin Usage Wiki

The JAXB Annotations Plugin enables MyBatis Generator (mbg) to add JAXB annotations to
the generated Java Model classes. This plugin supports serialization of generated Model class
fields or properties by adding @XmlAccessorType(XmlAccessType.FIELD) or @XmlAccessorType(XmlAccessType.PROPERTY)
to the generated model class, as specified in the MyBatis Generator's XML configuration file.

This plugin does not have any mandatory nested <property> elements. By default, in its simplest form (when no nested <property>
elements are specified) the behavior of this plugin is as detailed below:

+ All BaseRecord classes (and PrimaryKey classes, if generated), are annotated with the appropriate
@XmlAccessorType JAXB annotation (XmlAccessType.FIELD or XmlAccessType.PROPERTY).
+ Class fields corresponding to LOB columns in the BaseRecord classes and PrimaryKey classes, are **NOT** marshalled.
+ RecordWithBlob Classes are not annotated at all, because they contain only LOB columns.
+ Class names become root elements when marshalling. Generated model classes have their first letter
capitalized as is the Java standard. However, this plugin, when marshalling, converts the first letter
of the class names to lower case. The remainder of the class name is left unchanged.

To use this plugin with its default behavior, while specifing the serialization strategy as XmlAccessType.FIELD,
add the following line in the **`<context ....>`** element of the MyBatis generator's XML configuration file:
**`<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.FieldTypeJaxbAnnotations" />`**

To use this plugin with its default behavior, while specifing the serialization strategy as XmlAccessType.PROPERTY,
add the following line in the **`<context ....>`** element of the MyBatis generator's XML configuration file:
**`<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.PropertyTypeJaxbAnnotations" />`**


For additional details on how to customize this plugin, see the API docs available in the binary distribution. Some typical usage examples follow.

**The binary distribution of this plugin may be download from: [Download JAXB Annotations Plugin](https://github.com/mahiarmody/Mbg-Plugin-Jaxb/releases "Download JAXB Annotations Plugin")**

##Serialization of generated Model class fields Examples

**1. Simplest use - default behavior**

With the following excerpt of the MyBatis Generator XML configuration file, the Users class representing the Users table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.FieldTypeJaxbAnnotations" />
		....
		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table schema="public" tableName="Users" domainObjectName="Users">
			....
		</table>
		....
	</context>

Assuming the Users class did not have any fields representing LOB columns, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.FIELD)
	@XmlRootElement(name="users")
	public class Users {
		....
		....
	}

Assuming the Users class had one LOB field called photo, representing a BLOB column in the corresponding Users table, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.FIELD)
	@XmlRootElement(name="users")
	public class Users {
		....
		@XmlTransient
		private byte[] photo;
		....
	}
Notice that the photo field is annotated with the @XmlTransient annotation, indicating that it will not be serialized.

**2. To annotate LOB fields/columns as well**

Use the **marshalBlobColumns** property of this plugin to indicate that all LOB (both CLOB, BLOB, BFILE, etc.) columns
are to be serialized as well. Note that this property's name viz. "marshaBlobColumns" is case sensitive, while its value is case insensitive, and can be specified as true or TRUE or True or trUE etc.

When the **marshalBlobColumns** property is used, all LOB columns in all tables get serialized.

With the following excerpt of the MyBatis Generator XML configuration file, the CookingTutorial class representing the
CookingTutorial table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.FieldTypeJaxbAnnotations">
			<property name="marshalBlobColumns" value="true" />
		</plugin>
		....
		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table tableName="CookingTutorial" domainObjectName="CookingTutorial">
			....
		</table>
		....
	</context>

Assuming the CookingTutorial class did not have any fields representing LOB columns, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.FIELD)
	@XmlRootElement(name="cookingTutorial")
	public class CookingTutorial {
		....
		....
	}

Assuming the CookingTutorial class had a single LOB field called narrative, representing a CLOB column in the corresponding
CookingTutorial table, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.FIELD)
	@XmlRootElement(name="cookingTutorial")
	public class CookingTutorial {
		....
		private String narrative;
		....
	}
Note that the @XmlTransient annotation is not applied any more, since serialization of LOB columns is requested.


**3. To customize the generated JAXB annotations.**

This plugin supports customizing of the JAXB annotations on a per class or per class field basis.

Say, for instance the Users class had to also be annotated with the XmlAccessOrder.ALPHABETICAL annotation in addition to the XmlAccessType.FIELD annotation. Furthermore, when serialized, the root element needed to be displayed as USERS as opposed to the default users tag. Additionally, suppose the userId field of the Users class had to be serialized as an XML attribute, the password field was not be serialize at all, the login field was to be marked as a required XML attribute displayed as sign_in rather than login, and the photo class field corresponding to the BLOB photo column too was to be serialized. Then the following excerpt of the MyBatis Generator XML configuration file would be used to generate the desired JAXB customizations for the Users class only.

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.FieldTypeJaxbAnnotations">
			<property name="marshalBlobColumns" value="true" />
			<property name='public.Users' value='@XmlRootElement(name="USERS")~@XmlAccessorOrder(XmlAccessOrder.ALPHABETICAL)' />
			<property name='Public.Users.user_Id' value='@XmlAttribute' />
			<property name='Public.Users.Login' value='@XmlAttribute(name="sign_in",required=true)' />
			<property name='Public.Users.PassWord' value='@XmlTransient' />
		</plugin>

		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table schema="public" tableName="Users" domainObjectName="Users">
			....
		</table>
	</context>

The generated Users class would look like:

	@XmlAccessorType(XmlAccessType.FIELD)
	@XmlAccessorOrder(XmlAccessOrder.ALPHABETICAL)
	@XmlRootElement(name="USERS")
	public class Users {
		.....
		@XmlAttribute
		private Integer userId;

		@XmlAttribute(name="sign_in",required=true)
		private String login;

		@XmlTransient
		private String password;

		private byte[] photo;
		.....
		....
	}

Notice, that even though @XmlAccessorType(XmlAccessType.FIELD) is not explicitly specified for the Users class, it is added in by default. Note that the above configuration in the MyBatis Generator XML file only affects the Users class and none other. All other classes would follow the default serialization rules stated above. Furthermore, all LOB columns too would be annotated, along with the RecordWithBlob class.

To specify the JAXB annotations that apply to a particular java class field, specify the fully qualified (see below) table column name from which this java class field is derived in the "name" attribute of the nested `<property>` element. Specify the JAXB annotations applicable to this java class field, in the corresponding "value" attribute of the same nested <property> element.

Similarly, to indicate the JAXB annotations that apply to a particular java class itself, specify the fully qualified (see below) table name for which this java class is generated in the "name" attribute of the nested `<property>` element. Specify the JAXB annotations applicable to this java class, in the corresponding "value" attribute of the same nested <property> element.

+ Use a single tilde character (~) to seperate multiple JAXB annotations applicable to a single Java class or a single Java class field.
+ JAXB annotations will appear exactly as specified in the "value" attribute.
+ The use of spaces inside either the "name" or "value" attributes of the nested property element is illegal and will result in warnings while running this plugin.

Fully qualified table column names are specified as: `<schema name or Catalog name>.<table name>.<column name>`
Fully qualified table names are specified as: `<schema name or Catalog name>.<table name>`

If the `<table>` configuration element of the MyBatis Generator XML configuration file contains either the catalog or schema attribute, then it is generally the case that the fully qualified table and fully qualified column names too will include the starting `<schema name or catalog name>.` part.
Fully qualified table & column names are case insensitive.

Finally, note that the MyBatis Generator could generate between 1 to 3 classes corresponding to a single database table. (The number of classes generated for a single database table is determined by the defaultModelType attribute specified in the `<context ...>` element of the MyBatis Generator XML configuration file). All explicitly specified annotations for a given table will be applied to all generated class corresponding to that table. Of course, the WithBLOBs tables would not be annotated unless the marshalBlobColumns property is set to true.

When no explicit annotations are specified for a table, the default rules mentioned above will be applicable.



##Serialization of generated Model class properties Examples

**1. Simplest use - default behavior**

With the following excerpt of the MyBatis Generator XML configuration file, the Users class representing the Users table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.PropertyTypeJaxbAnnotations" />
		....
		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table schema="public" tableName="Users" domainObjectName="Users">
			....
		</table>
		....
	</context>

Assuming the Users class did not have any properties (methods) representing LOB columns, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.PROPERTY)
	@XmlRootElement(name="users")
	public class Users {
		....
		....
	}

Assuming the Users class had one LOB property (method) called getPhoto(), representing a BLOB column in the corresponding Users table, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.PROPERTY)
	@XmlRootElement(name="users")
	public class Users {
		....
		@XmlTransient
		public byte[] getPhoto() {
			....
		}
		....
	}
Notice that the getPhoto() property (method) is annotated with the @XmlTransient annotation, indicating that it will not be serialized.

**2. To annotate LOB fields/columns as well**

Use the **marshalBlobColumns** property of this plugin to indicate that all LOB (both CLOB, BLOB, BFILE, etc.) columns
are to be serialized as well. Note that this property's name viz. "marshaBlobColumns" is case sensitive, while its value is case insensitive, and can be specified as true or TRUE or True or trUE etc.

When the **marshalBlobColumns** property is used, all LOB columns in all tables get serialized.

With the following excerpt of the MyBatis Generator XML configuration file, the CookingTutorial class representing the
CookingTutorial table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.PropertyTypeJaxbAnnotations">
			<property name="marshalBlobColumns" value="true" />
		</plugin>
		....
		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table tableName="CookingTutorial" domainObjectName="CookingTutorial">
			....
		</table>
		....
	</context>

Assuming the CookingTutorial class did not have any property (method) representing LOB columns, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.PROPERTY)
	@XmlRootElement(name="cookingTutorial")
	public class CookingTutorial {
		....
		....
	}

Assuming the CookingTutorial class had a single LOB property (method) called getNarrative(), representing a CLOB column in the corresponding CookingTutorial table, the generated Users class would look like:

	@XmlAccessorType(XmlAccessType.PROPERTY)
	@XmlRootElement(name="cookingTutorial")
	public class CookingTutorial {
		....
		public String getNarrative() {
			....
		}
		....
	}
Note that the @XmlTransient annotation is not applied any more, since serialization of LOB columns is requested.


**3. To customize the generated JAXB annotations.**

This plugin supports customizing of the JAXB annotations on a per class or per class property (method) basis.

Say, for instance the Users class had to also be annotated with the XmlAccessOrder.ALPHABETICAL annotation in addition to the XmlAccessType.PROPERTY annotation. Furthermore, when serialized, the root element needed to be displayed as USERS as opposed to the default users tag. Additionally, suppose the getUserId() property (method) of the Users class had to be serialized as an XML attribute, the getPassword() property (method) was not be serialize at all, the getLogin() property (method) was to be marked as a required XML attribute displayed as sign_in rather than login, and the getPhoto() property (method) corresponding to the BLOB photo column too was to be serialized. Then the following excerpt of the MyBatis Generator XML configuration file would be used to generate the desired JAXB customizations for the Users class only.

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.jaxbAnnotations.PropertyTypeJaxbAnnotations">
			<property name="marshalBlobColumns" value="true" />
			<property name='public.Users' value='@XmlRootElement(name="USERS")~@XmlAccessorOrder(XmlAccessOrder.ALPHABETICAL)' />
			<property name='Public.Users.user_Id' value='@XmlAttribute' />
			<property name='Public.Users.Login' value='@XmlAttribute(name="sign_in",required=true)' />
			<property name='Public.Users.PassWord' value='@XmlTransient' />
		</plugin>

		<jdbcConnection .... />
		<javaModelGenerator .... />
		<sqlMapGenerator .... />
		<javaClientGenerator .... />

		<table schema="public" tableName="Users" domainObjectName="Users">
			....
		</table>
	</context>

The generated Users class would look like:

	@XmlAccessorType(XmlAccessType.PROPERTY)
	@XmlAccessorOrder(XmlAccessOrder.ALPHABETICAL)
	@XmlRootElement(name="USERS")
	public class Users {
		.....
		.....
		@XmlAttribute
		public Integer getUserId() {
			.....
		}

		@XmlAttribute(name="sign_in",required=true)
		public String getLogin() {
			.....
		}

		@XmlTransient
		public String getPassword() {
			.....
		}

		public byte[] getPhoto() {
			.....
		}
		.....
		....
	}

Notice, that even though @XmlAccessorType(XmlAccessType.PROPERTY) is not explicitly specified for the Users class, it is added in by default. Note that the above configuration in the MyBatis Generator XML file only affects the Users class and none other. All other classes would follow the default serialization rules stated above. Furthermore, all LOB columns too would be annotated, along with the RecordWithBlob class.

To specify the JAXB annotations that apply to a particular java class property (method), specify the fully qualified (see below) table column name from which this java class property is derived, in the "name" attribute of the nested `<property>` element. Specify the JAXB annotations applicable to this java class property, in the corresponding "value" attribute of the same nested `<property>` element.

Similarly, to indicate the JAXB annotations that apply to a particular java class itself, specify the fully qualified (see below) table name for which this java class is generated in the "name" attribute of the nested `<property>` element. Specify the JAXB annotations applicable to this java class, in the corresponding "value" attribute of the same nested `<property>` element.

+ Use a single tilde character (~) to seperate multiple JAXB annotations applicable to a single Java class or a single Java class property (method).
+ JAXB annotations will appear exactly as specified in the "value" attribute.
+ The use of spaces inside either the "name" or "value" attributes of the nested `<property>` element is illegal and will result in warnings while running this plugin.

Fully qualified table column names are specified as: `<schema name or Catalog name>.<table name>.<column name>`
Fully qualified table names are specified as: `<schema name or Catalog name>.<table name>`

If the `<table>` configuration element of the MyBatis Generator XML configuration file contains either the catalog or schema attribute, then it is generally the case that the fully qualified table and fully qualified column names too will include the starting `<schema name or catalog name>.` part.
Fully qualified table & column names are case insensitive.

Finally, note that the MyBatis Generator could generate between 1 to 3 classes corresponding to a single database table. (The number of classes generated for a single database table is determined by the defaultModelType attribute specified in the `<context ...>` element of the MyBatis Generator XML configuration file). All explicitly specified annotations for a given table will be applied to all generated class corresponding to that table. Of course, the WithBLOBs tables would not be annotated unless the marshalBlobColumns property is set to true.

When no explicit annotations are specified for a table, the default rules mentioned above will be applicable.
