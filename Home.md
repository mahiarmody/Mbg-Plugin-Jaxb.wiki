Welcome to the Mbg-Plugin-Jaxb wiki!

#JAXB Annotations Plugin Wiki

The JAXB Annotations Plugin enables MyBatis Generator (mbg) to generate JAXB annotations for
the generated Java Model classes. This plugin supports serialization of generated Model class
fields or properties by adding @XmlAccessorType(XmlAccessType.FIELD) or @XmlAccessorType(XmlAccessType.PROPERTY)
to the generated model class, as specified in the MyBatis Generator's XML configuration file.

This plugin does not have any mandatory nested <property> elements. By default, in its simplest form (when no nested <property>
elements are specified) the behavior of this plugin is as detailed below:

+ All BaseRecord classes (and PrimaryKey classes, if generated), are annotated with the appropriate
@XmlAccessorType JAXB annotation. That is XmlAccessType.FIELD or XmlAccessType.PROPERTY
+ Class fields corresponding to LOB columns in the BaseRecord classes and PrimaryKey classes, are **NOT** marshalled.
+ RecordWithBlob Classes are not annotated at all, because they contain only LOB columns.
+ Class names become root elements when marshalling. Generated model classes have their first letter
capitalized as is the Java standard. However, this plugin, when marshalling, converts the first letter
of the class names to lower case. The remainder of the class name is left unchanged.

To use this plugin with its default behavior, while specifing the serialization strategy as XmlAccessType.FIELD,
add the following line in the **`<context ....>`** element of the MyBatis generator's XML configuration file:
**`<plugin type="org.mybatis.generator.plugins.annotations.FieldTypeJaxbAnnotations" />`**

To use this plugin with its default behavior, while specifing the serialization strategy as XmlAccessType.PROPERTY,
add the following line in the **`<context ....>`** element of the MyBatis generator's XML configuration file:
**`<plugin type="org.mybatis.generator.plugins.annotations.PropertyTypeJaxbAnnotations" />`**


For additional details on how to customize this plugin, see the API docs available in the binary distribution.

The binary distribution of this plugin may be download from: [Download JAXB Annotations Plugin](https://github.com/mahiarmody/Mbg-Plugin-Jaxb/releases "Download JAXB Annotations Plugin")

##Serialization of generated Model class fields Examples

**1. Simplest use - default behavior**

With the following excerpt of the MyBatis Generator XML configuration file, the Users class representing the Users table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.annotations.FieldTypeJaxbAnnotations" />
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

Assuming the Users class had one LOB field called photo, representing a BLOB column in the corresponding users table, the generated Users class would look like:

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
are to be serialized as well. Note that this property's name viz. "marshaBlobColumns" is case sensitive, while its value is case insensitive, and be specified as true or TRUE or True or trUE etc.

With the following excerpt of the MyBatis Generator XML configuration file, the CookingTutorial class representing the
CookingTutorial table would be generated as shown below:

	<context ....">
		....
		<plugin type="org.mybatis.generator.plugins.annotations.FieldTypeJaxbAnnotations">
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


3. To customize the generated JAXB annotations.

This plugin supports customizing of the JAXB annotations as well on a per class or per class field basis. 

##Serialization of generated Model class properties Examples
