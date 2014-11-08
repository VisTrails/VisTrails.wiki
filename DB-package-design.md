# Overview
 
The idea is to keep the db part of VisTrails self-contained. It will be able to load, query, and store VisTrails data, but the package will be separable from the rest of VisTrails. In addition, we want the data storage to be independent of its python representation. Not only do we want to be able to plug in RDBMS or XML storage, but we also want to be able to use different representations of workflow and provenance data. For this reason, the db package is segmented into three major layers:

 * persistence - classes that read and write python domain objects to storage
 * domain - classes which simply serve as containers for VisTrails data
 * service - classes which are directly called from the outside - the API

In addition, there are three other pieces of the db package that function behind the scenes:

 * specs - XML documents that describe both the persistence and domain layers
 * bin - classes which auto-generate persistence and domain base classes from the specs
 * schemas - schemas which are auto-generated from the specs

Thus, everything in the package relies on the specs directory. Each spec simply describes the python domain class along with the information required to determine how they are stored for a given representation. An example spec looks like:

```xml
<object name="action">
  <layout>
    <xml name="action" nodeType="xs:element"/>
    <sql table="action"/>
  </layout>

  <property name="id" type="long" primaryKey="true">
    <xml nodeType="xs:attribute" type="xs:int"/>
    <sql type="int"/>
  </property>

  <property name="prev_id" type="long">
    <xml nodeType="xs:attribute" type="xs:int"/>
    <sql type="int"/>
  </property>

  <property name="time" type="long">
    <xml nodeType="xs:attribute" type="xs:int"/>
    <sql type="int"/>
  </property>

  <property name="date" type="str">
    <xml nodeType="xs:attribute" type="xs:date"/>
    <sql type="date"/>
  </property>
  
  <property name="user" type="str">
    <xml nodeType="xs:attribute" type="xs:string"/>
    <sql type="varchar(255)"/>
  </property>

  <property name="actionType" type="str">
    <xml inferred="true" choice="operation"/>
    <sql column="action_type" type="char(16)"/>
  </property>

  <choice name="operation" discriminator="actionType" mapping="one-to-one">
    <property name="add" ref="true" object="add">
      <xml nodeType="xs:element"/>
    </property>

    <property name="delete" ref="true" object="delete">
      <xml nodeType="xs:element"/>
    </property>

    <property name="change" ref="true" object="change">
      <xml nodeType="xs:element"/>
    </property>
  </choice>
    
  <property name="parentType" type="str" inverse="true">
    <sql column="parent_type" type="char(16)"/>
  </property>

  <choice name="parent" discriminator="parentType" inverse="true" 
	  mapping="many-to-one">
    <property ref="true" object="vistrail">
      <sql column="parent_id" type="int"/>
    </property>
    <property ref="true" object="macro">
      <sql column="parent_id" type="int"/>
    </property>
  </choice>
</object>
```

Currently, the native XML and SQL schemas are defined by the spec. One could add another spec for a different type of schema (eg RDF) to these specs (if it can be easily mapped to our structure) or create an entirely new set of specs to simply marshall in the data, and use python to translate so VisTrails can use it.

# Schemas

* XML
  * [wiki:VistrailSchema Vistrail] - [wiki:VistrailSchemaViz Visual Schema]
  * [wiki:WorkflowSchema Workflow] - [wiki:WorkflowSchemaViz Visual Schema]
  * [wiki:LogSchema Log] - [wiki:LogSchemaViz Visual Schema]
* SQL
  * [wiki:SQLSchema SQL Schema]

The major changes are the additon of a workflow schema and the modification of the vistrail schema to mirror the workflow entities. For example, the workflow schema defines a standalone module element that contains parameters, annotations, and ports as child elements. The vistrail schema allows the exact same element to be added as the argument to an add action. In addition, the vistrail schema also supports adds to existing elements so an add action could add a parameter to an existing module at a later time, but again that parameter has the exact same representation as it would if that workflow were to be materialized. Thus, in a simple add/delete model (no changes to existing elements), a workflow could be materialized by simply taking of the arguments of add actions and deleting those that are referenced in delete actions.

The SQL schema mirrors the XML schema, but it links "backwards" and we have to enforce a hierarchy on it. Where for an XML element, you can easily access child nodes, for SQL, you select child relations by selecting where the parent id of the child matches the node's id.

# Example Vistrail

```xml
<?xml version="1.0"?>
<vistrail xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="vistrail.xsd"
          id="1" version="0.5.0">
  <action id="1" prevId="0" time="2" user="dakoop" date="2007-01-31">
    <add id="1" what="module" objectId="0" parentObjId="0">
      <module id="0" name="vtkStructuredPointsReader" cache="1">
	<location id="0" x="-0.291970795933" y="3.10948905109"/>
      </module>
    </add>
  </action>
  <action id="2" prevId="1" time="3" user="dakoop" date="2007-01-31">
    <add id="2" what="module" objectId="1" parentObjId="0">
      <module id="1" name="vtkContourFilter" cache="1">
	<location id="1" x="144.856179302" y="-147.862565155"/>
      </module>
    </add>
  </action>
  <action id="3" prevId="2" time="6" user="dakoop" date="2007-01-31">
    <add id="3" what="parameter" objectId="0" parentObjId="0">
      <parameter id="0" name="SetFileName" alias="">
	<argument id="0" type="String" value="../examples/data/head.120.vtk"/>
      </parameter>
    </add>
  </action>
  <action id="4" prevId="3" time="8" user="dakoop" date="2007-01-31">
    <add id="4" what="connection" objectId="0" parentObjId="0">
      <connection id="0">
	<source id="0" port="SetInputConnection0(vtkAlgorithmOutput)"/>
	<destination id="0" port="GetOutputPort0(vtkAlgorithmOutput)"/>
      </connection>
    </add>
  </action>
  <action id="5" prevId="4" time="10" user="dakoop" date="2007-01-31">
    <add id="5" what="annotation" objectId="0" parentObjId="0" parentType="workflow">
      <annotation id="0" key="source" value="somewhere out there"/>
    </add>
  </action>
  <action id="7" prevId="5" time="14" user="dakoop" date="2007-01-31">
    <add id="7" what="parameter" objectId="1" parentObjId="1">
      <parameter id="1" name="SetValue" alias="">
	<argument id="1" type="Integer" value="1"/>
      </parameter>
    </add>
  </action>
  <action id="8" prevId="7" time="15" user="dakoop" date="2007-01-31">
    <add id="8" what="argument" objectId="2" parentObjId="1">
      <argument id="2" type="Float" value="125.0"/>
    </add>
  </action>
  <action id="9" prevId="8" time="16" user="dakoop" date="2007-01-31">
    <change id="9" what="argument" objectId="2">
      <key>value</key>
      <value>179.0</value>
    </change>
  </action>
  <action id="10" prevId="9" time="17" user="dakoop" date="2007-01-31">
    <delete id="10" what="connection" objectId="0" parentObjId="0"/>
  </action>
  <tag id="1" name="setup" time="16"/>
</vistrail>
```

# Questions

1. How do we want to deal with data that is not native to VisTrails? For example, a system like Taverna may store different data than we do - some we can translate, some we want to leave as is. We still want to keep the representation and provenance of this data.
  * Currently in the schema, we have an "other" type that could store this information
1. For SQL, we need to store ids for more objects in order to join. For XML, we can simply look at the DOM. Should we include ids in XML or not?
1. What should the layout of python objects be? For example, a vistrail contains a collection of objects. Should these be stored in a dictionary keyed by the id/time?
1. Getting the list of dao objects to the auto-gen code.
1. How is the core package going to interact with db?
  * It should get domain objects from the db layer, read/write them, and pass them back to the db layer to be stored