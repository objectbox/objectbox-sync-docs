---
description: >-
  Ensure smooth data synchronization between MongoDB and ObjectBox by correctly
  mapping data and types.
---

# MongoDB Data Mapping

The ObjectBox data model defines types, which are mapped to MongoDB collections. Similarly, the properties of a type are mapped to fields (keys) inside a MongoDB document. The mapping is done via the names of the types and properties.
If the names do not match, you can [define "external names"](#name-mapping) to specify different names on the MongoDB side.

Some MongoDB field types like strings match ObjectBox types and thus do not need additional mapping information. More specialized types need "external types" to be defined in the ObjectBox data model to match the MongoDB field types. This page explains how to do this.

## Objects and Documents

When you compare the data structure of simple data elements, the difference is not significant. Without nested data, the main difference you will note is the ID type.

<figure><img src="../.gitbook/assets/ObjectVsDocument (1).png" alt="Comparison of ObjectBox Object and MongoDB Document structure" width="563"><figcaption><p>Figure 1: ObjectBox Object vs. MongoDB Document (Simplified)</p></figcaption></figure>

Note: nested documents are supported via the ObjectBox "flex properties" type or JSON strings. See the section below for details. 

## Name mapping

{% hint style="info" %}
If you are fine with using the same names in ObjectBox and MongoDB, there is no further configuration needed.
{% endhint %}

By default, the names defined in the ObjectBox data model are used in MongoDB collections and fields.
For example, if you have a type called "Person" with a property called "name", the collection will be named "Person" and the field will be named "name".

If you want to use different names on the MongoDB side, you can define "external names" next to the ObjectBox name.
Maybe you have an existing MongoDB database with a different naming convention.
For example, you want to use `camelCase` for property names in ObjectBox and `snake_case` for property names in MongoDB.

External names are defined in the ObjectBox data model (the entities) in your application code.
They can be applied to types, properties and many-to-many relations.
Then, as usual, you take the generated JSON model file to the Sync Server to let it know about the external names. 

### Example

In the ObjectBox model, which is defined in your programming language, you define a "external name" annotation.
The following example shows a simple model with a "Person" type and two properties: "name" and "lastName".
The "Person" type and the "lastName" property use different names on the MongoDB side.

{% tabs %}
{% tab title="Java" %}
```java
@ExternalName("person_collection")
@Entity
@Sync
public class Person {
    // No external name annotation needed if "name" is used in MongoDB as well
    public String name;
    
    @ExternalName("last_name")
    public String lastName;
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
@ExternalName("person_collection")
@Entity
@Sync
data class Person(
    // No external name annotation needed if "name" is used in MongoDB as well
    var name: String,
    
    @ExternalName("last_name")
    var lastName: String
)
```
{% endtab %}

{% tab title="Swift" %}
```swift
// objectbox: entity, sync
// objectbox: externalName="person_collection"
class Person {
    // No external name annotation needed if "name" is used in MongoDB as well
    var name: String
    
    // objectbox: externalName="last_name"
    var lastName: String
}
```
{% endtab %}

{% tab title="Dart/Flutter" %}
```dart
@Entity
@Sync
@ExternalName("person_collection")
class Person {
    // No external name annotation needed if "name" is used in MongoDB as well
    String name;
    
    @ExternalName("last_name")
    String lastName;
}
```
{% endtab %}

{% tab title="Python" %}
```python
@SyncEntity()
@Entity(external_name="person_collection")
class Person:
    id = Id
    # No external name needed if "name" is used in MongoDB as well
    name = String

    last_name = String(external_name="last_name")  # "lastName" in ObjectBox
```

Python stores property names in camelCase, e.g. `last_name` as `lastName`.
Alternatively, to use the names as written in Python in both ObjectBox and MongoDB (e.g. `last_name`),
use `@Entity(python_names=True)` instead of external names for properties.
{% endtab %}

{% tab title="C/C++ (using Generator)" %}
```cpp
/// objectbox: sync
/// objectbox: external-name=person_collection
table Person {
    // No external name annotation needed if "name" is used in MongoDB as well
    name: string;
    
    /// objectbox: external-name=last_name
    lastName: string;
}
```
{% endtab %}

{% tab title="Go" %}
```go
// This is not yet released in Go; will likely look like this:
// `objectbox:"sync,externalName=person_collection"`
type Person struct {
    // No external name annotation needed if "name" is used in MongoDB as well
    Name string
    
    // `objectbox:"externalName=last_name"`
    LastName string
}
```
{% endtab %}
{% endtabs %}

Once the code generation kicked in, the JSON model file will also be updated (you do not edit it manually).
Then the JSON model file should contain values looking like this:

```json
{
  "...": "...",
  "name": "lastName",
  "externalName": "last_name",
  "....": "..."  
}
```

## ID mapping

ObjectBox Sync automatically maps IDs when syncing with an external system like MongoDB. This way, you can use the native IDs in each system: 64-bit integer IDs in ObjectBox and, for example, 12-byte object IDs in MongoDB. This also means that the MongoDB ID is not present in ObjectBox objects and vice versa.

{% hint style="warning" %}
ObjectBox IDs are only valid on their local device. Do not store them manually (apart from relations) e.g. as a custom list or vector, when you want to sync to other devices.\
For details, you can refer to the [internal ID mapping docs](../data-model/object-ids.md) that occurs on each ObjectBox device.
{% endhint %}

### Special ID types

If you only use standard MongoDB object IDs, you do not need to do anything special. This section is only relevant if you want to use other ID types.

ObjectBox supports most common ID types offered by MongoDB. IDs of **incoming documents from MongoDB** are automatically detected and mapped to ObjectBox local IDs (always 64-bit integers). This mapping is persisted, and thus any change made on the ObjectBox side can be mapped back to the initial ID type and value.

For **newly created (inserted) objects on the ObjectBox side,** a new MongoDB object ID (OID) is created by default. You can customize the MongoDB ID types in the ObjectBox data model: for the ID property, define an "external property type" on the ID property. Then, ObjectBox will create a new UUID-based ID for the MongoDB document. 

{% tabs %}
{% tab title="Java" %}
```java
@ExternalType(ExternalPropertyType.UUID)
private long id;
```
Available external types for IDs: `MongoId` (default), `UUID` (UUIDv7), `UUIDString` (UUIDv7 stored as string), `UUIDV4`, `UUIDV4String`.
{% endtab %}

{% tab title="Swift" %}
```swift
// objectbox: externalType="uuid"
var id: Int
```

Available external types for IDs: `mongoId` (default), `uuid` (UUIDv7), `uuidString` (UUIDv7 stored as string), `uuidV4`, `uuidV4String`.
{% endtab %}

{% tab title="Dart/Flutter" %}
```dart
@Id()
@ExternalType(type: ExternalPropertyType.uuid)
int id = 0;
```

Available external types for IDs: `mongoId` (default), `uuid` (UUIDv7), `uuidString` (UUIDv7 stored as string), `uuidV4`, `uuidV4String`.
{% endtab %}

{% tab title="Python" %}
```python
id = Id(external_type=ExternalPropertyType.UUID)
```

Available external types for IDs: `MONGO_ID` (default), `UUID` (UUIDv7), `UUID_STRING` (UUIDv7 stored as string),
`UUID_V4`, `UUID_V4_STRING`.
{% endtab %}
{% tab title=".fbs (C, C++, JS)" %}
FlatBuffers schema file (in combination with ObjectBox Generator):

```
/// objectbox:external-type=Uuid
id: ulong;
```

Available external types for IDs: `MongoId` (default), `Uuid` (UUIDv7), `UuidString` (UUIDv7 stored as string), `UuidV4`, `UuidV4String`.
{% endtab %}
{% endtabs %}

The following table shows the supported ID types (note that IDs are always 64-bit integers on the ObjectBox side):

| MongoDB type                    | Incoming from MongoDB | IDs for new documents created in ObjectBox           |
|:--------------------------------|:---------------------:|:-----------------------------------------------------|
| Object ID                       |          ✅           | ✅ This is the default type (external type: MongoId) |
| UUID (Binary with UUID subtype) |          ✅           | ✅ External types: Uuid (V7) or UuidV4               |
| String                          |          ✅           | ✅ External types: UuidString (V7) or UuidV4String   |
| Binary                          |          ✅           | Uses default MongoDB Object ID                       |
| Int64                           |          ✅           | Uses default MongoDB Object ID                       |
| Int32                           |          ✅           | Uses default MongoDB Object ID                       |

Note that `UuidString` and `UuidV4String` are only supported for ID properties.
For external types of regular (non-ID) properties, see [Special Types](#special-types) below.

## Property/Field type mapping

### Standard Types

Most standard types do not need an explicit mapping between ObjectBox (also used in your programming language) and MongoDB:

* Strings
* Integers: integers with 8, 16 or 32 bits map to MongoDB Int32, integers with 64 bits map to MongoDB Int64
* Floating point numbers: double and float types both map to MongoDB Double
* Booleans
* Dates: Date maps to MongoDB Date, DateNano maps to MongoDB Int64
* Arrays/Vectors of standard types map to a MongoDB array (all elements have the same type, heterogeneous types are discussed below)

### Special Types

MongoDB defines several special types that do not have direct equivalents in ObjectBox. To handle these types, you can define **external property types** in your ObjectBox data model. This allows you to map ObjectBox properties to more specific MongoDB field types. For example, a string in your programming language can represent various MongoDB field types, such as a string, UUID, a Decimal128, etc. The following table lists the possible mappings:

| ObjectBox Property Type | External Property Type |   MongoDB Field Type   |
|:-----------------------:|:----------------------:|:----------------------:|
|   Bytes (byte vector)   |           -            |         Binary         |
|   Bytes (byte vector)   |       Decimal128       |       Decimal128       |
|   Bytes (byte vector)   |        MongoId         |        ObjectId        |
|   Bytes (byte vector)   |      MongoBinary       | Binary/dynamic subtype |
|   Bytes (byte vector)   |          Uuid          |      Binary/UUID       |
|   Bytes (byte vector)   |         UuidV4         |      Binary/UUID       |
|          Flex           |           -            |         Object         |
|          Flex           |        FlexMap         |         Object         |
|          Flex           |       FlexVector       |         Array          |
|    Long (64-bit int)    |           -            |         Int64          |
|    Long (64-bit int)    |     MongoTimestamp     |       Timestamp        |
|         String          |           -            |         String         |
|         String          |       Decimal128       |       Decimal128       |
|         String          |       JavaScript       |   JavaScript (Code)    |
|         String          |      JsonToNative      |      Object/Array      |
|         String          |        MongoId         |        ObjectId        |
|         String          |          Uuid          |      Binary/UUID       |
|         String          |         UuidV4         |      Binary/UUID       |
|      String Vector      |           -            |  Array (strings only)  |
|      String Vector      |       MongoRegex       |         Regex          |

The external property types are defined as part of your data model on the "client" side using the external property types annotation. Check the docs for your specific ObjectBox API.

**Notes:**

* The **Flex type** is discussed in more detail in separate sections below (nested documents and arrays). Note that the flex type is not available on all ObjectBox platforms yet.
* **JsonToNative** is discussed in more detail in separate sections below (nested documents and arrays).
* **MongoBinary**: on the ObjectBox side, this is encoded as a byte vector with a 4 bytes prefix.
  The first 3 bytes are reserved and must be zero. The 4th byte defines the MongoDB binary sub type.
  After the 4 bytes prefix, the actual binary content follows.
* **MongoRegex**: on the ObjectBox side, a string vector with exactly 2 elements is created.
  The first element is the regex pattern, the second element is the regex options (index 0: pattern, index 1: options).
* MongoDB has the following deprecated types, which are currently not supported: Undefined, DBPointer, Symbol.
  If you rely on these types, please contact us. We may provide at least some support for these types.
* **ID properties** are not listed in the table above.
  External property types for ID properties, e.g. `Uuid` or `UuidString`, are documented in [Special ID types](#special-id-types).
* **MongoIdVector** and **UuidVector** are external types for many-to-many relations, not for properties.
  See [Many-to-Many Relations](#many-to-many-relations) below.

**Example:** a string that is mapped to a Decimal128 on the MongoDB side

{% tabs %}
{% tab title="Java" %}
```java
@ExternalType(ExternalPropertyType.DECIMAL_128)
private String decimalString;

/** Constructs a BigDecimal from the decimal string */
BigDecimal asBigDecimal() {
    return new BigDecimal(decimalString);
}
```

Note: the `asBigDecimal()` is optional as it only showcases how one could use more convenient native types on the Java side instead of strings. 
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
@ExternalType(ExternalPropertyType.DECIMAL_128)
var decimalString: String? = null
```
{% endtab %}

{% tab title="Swift" %}
```swift
// objectbox: externalType="decimal128"
var decimalString: String?
```
{% endtab %}

{% tab title="Dart/Flutter" %}
```dart
@ExternalType(type: ExternalPropertyType.decimal128)
String decimalString;
```
{% endtab %}

{% tab title="Python" %}
```python
decimal_string = String(external_type=ExternalPropertyType.DECIMAL128)
```
{% endtab %}
{% tab title=".fbs (C, C++, JS)" %}
FlatBuffers schema file (in combination with ObjectBox Generator):

```
/// objectbox:external-type=Decimal128
decimalString: string;
```
{% endtab %}
{% endtabs %}

## To-One Relations

{% hint style="info" %}
If you want to learn more about ObjectBox relations, check the [relation documentation](https://docs.objectbox.io/relations).
{% endhint %}

ObjectBox Sync also automatically maps IDs used in relations.

Consider ObjectBox to-one relations, which have a single relation property pointing to another object using a 64-bit integer ID.
In Python, this is a `Relation` property, e.g. `mother_id = Relation(Person)` (stored as `motherId`). This becomes a reference field in MongoDB's document containing the MongoDB object ID (OID). See the following illustration for an example:

<figure><img src="../.gitbook/assets/ObjectVsDocument-Parent (1).png" alt="To-One Relationship Example: motherId mapping" width="563"><figcaption><p>Figure 2: To-One Relationship Example (motherId)</p></figcaption></figure>

The supported ID types also apply for relations. For example, if a "Person" document uses a UUID as its `_id` field value, relations to it would also use the UUID as the relation ID on the MongoDB side.

## Many-to-Many Relations

Many-to-many relations work a bit differently. As illustrated in the table above, many-to-many relations work differently in ObjectBox and MongoDB. For mapping between them, the following rules apply:

* On the MongoDB side, many-to-many relations are stored as an array of ID references:
  * The IDs are stored inside the document "owning" the relationship.
  * The owning side of a relationship is always the same type (collection).
  * If you want to, you can make this relation bidirectional by adding IDs to the "target side" of the relationship. Do not make this visible in the ObjectBox data model.
* On the ObjectBox side, its native many-to-many relationships are used:
  * They are bidirectional, e.g. you can define it on the owning and target side.
  * They can be updated efficiently without touching the object.
  * They can be used in queries to link types (aka join).

As to-many relations consist of ID values, all supported types can be used. In theory, different ID types can be used in the same to-many relation. However, it is usually good practice to stick to a single ID type per MongoDB collection if possible.

Many-to-many relations can also declare an external type, which describes the array of ID references on the MongoDB side:
`MongoIdVector` for an array of ObjectIds or `UuidVector` for an array of binary UUIDs.
The IDs written to MongoDB always follow the ID mapping of the target type (see [Special ID types](#special-id-types)),
so the declared type should match the ID type of the target collection.

## Nested Documents

MongoDB documents are key-value pairs. And because values may be documents, it is possible to have documents inside a document. This is known as "nested documents", "embedded documents" or "sub documents". ObjectBox offers two ways to handle this: [flex properties](https://docs.objectbox.io/advanced/custom-types#flex-properties) and JSON strings.

The following table shows the current support for the two variants per programming language:

| Programming Language | Flex | JSON String |
|----------------------|:----:|:-----------:|
| Java                 |  ✅   |      ✅      |
| Kotlin               |  ✅   |      ✅      |
| Swift                |      |      ✅      |
| Dart/Flutter         |      |      ✅      |
| Python               |  ✅   |      ✅      |
| C and C++            |      |      ✅      |

### Flex Properties Mapping

To map nested documents with [flex properties](https://docs.objectbox.io/advanced/custom-types#flex-properties), you define maps with string keys in your entity definition directly on the ObjectBox side:

{% tabs %}
{% tab title="Java" %}
```java
@Nullable Map<String, Object> stringMap;
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
var myStringMap: MutableMap<String, Any?>? = null
```
{% endtab %}

{% tab title="Python" %}
```python
string_map = Flex  # e.g. a dict with string keys
```
{% endtab %}
{% endtabs %}

Flex properties characteristics and notes:

* Directly access the data as maps in your code
* Nested documents and arrays are supported
* The precision of integer types on the MongoDB side may change, e.g. Int32 to Long (64-bit) 
* The order of keys is not preserved

### JSON String Mapping

An alternative is to store the nested document as a JSON string on the ObjectBox side. This is done with a standard string property and the external property type "JSON to native". Thus, on the ObjectBox side, you can use a JSON API of your choice to access the nested document.

{% tabs %}
{% tab title="Java" %}
```java
@ExternalType(ExternalPropertyType.JSON_TO_NATIVE)
private String myNestedDocumentJson;
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
@ExternalType(ExternalPropertyType.JSON_TO_NATIVE)
var myNestedDocumentJson: String? = null
```
{% endtab %}
{% tab title="Dart/Flutter" %}
```dart
@ExternalType(type: ExternalPropertyType.jsonToNative)
String? myNestedDocumentJson;
```
{% endtab %}

{% tab title="Python" %}
```python
my_nested_document_json = String(external_type=ExternalPropertyType.JSON_TO_NATIVE)
```
{% endtab %}

{% tab title="Swift" %}
```swift
// objectbox: externalType="jsonToNative"
var myNestedDocumentJson: String?
```
{% endtab %}
{% tab title=".fbs (C, C++, JS)" %}
FlatBuffers schema file (in combination with ObjectBox Generator):

```
/// objectbox:external-type=JsonToNative
myNestedDocumentJson: string;
```
{% endtab %}
{% endtabs %}

JSON string characteristics and notes:

* JSON API to access the data
* Nested documents and arrays are supported
* The precision of integer types on the MongoDB side may change, e.g. Int32 to Long (64-bit)
* The order of keys is preserved

## Heterogeneous Arrays

{% hint style="info" %}
Homogeneous arrays (all values of the same type) are mapped automatically by ObjectBox.
{% endhint %}

Similar to nested documents, arrays with values of different types can be used inside a MongoDB document. This is supported in ObjectBox and MongoDB. The same rules apply as for nested documents.

### Flex Properties Mapping

To map nested arrays, you define lists in your entity definition directly on the ObjectBox side:

{% tabs %}
{% tab title="Java" %}
```java
@ExternalType(ExternalPropertyType.FLEX_VECTOR)
Object myArray;
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
var myArray: MutableList<Any?>? = null
```
{% endtab %}

{% tab title="Python" %}
```python
my_array = Flex  # e.g. a list with values of different types
```
{% endtab %}
{% endtabs %}

### JSON String Mapping

Exactly the same approach as for nested documents applies (see above). Instead of a JSON object, a JSON array is used.
