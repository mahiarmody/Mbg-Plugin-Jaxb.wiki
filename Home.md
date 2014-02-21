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


##Serialization of generated Model class properties Examples
